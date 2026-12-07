---
title: Native Bridge
---

In a small number of use cases, our customer could have the following scenario:

- They are experiencing large performance bottlenecks due to:
  - Having a very large (typically Flex based) application
  - Having slower/older end user machines
  - A combination of a heavy application and slower machines
- They only have a small number of end users, that provide a lot of value.

This specific case is typically a corporate application, but doesn't necessarily have to be.

In this specific use case, we will offer our 'Native Bridge' to the customer.

## What does the Native Bridge do?

The Native Bridge removes some of the computational load from the end users machine, and onto a Websockets server hosted by the customer. It communicates entirely via Websockets messages, exchanging primarily I/O information (mouse and keyboard inputs, video and audio outputs). We find that the Native Bridge dramatically improves performance for end users.

We call this component the 'Native Bridge' because it bridges the gap to near native-like speed.

We typically don't ship the Native Bridge until a user has tested CheerpX in its standard deployment, because in an ideal scenario CheerpX would work right out of the box for the user.

There are two drawbacks when using the Native Bridge:

- It adds an additional complexity to the installation procedure.
- The customer incurs a hosting cost. Before, the cost for hosting and running CheerpX was 0, because it only required a simple HTTP server. Now, computational cost becomes a factor.

## How is the Native Bridge installed?

The Native Bridge is a containerised service packaged as a Docker container. It comes shipped as a standard .tar file, which can be loaded into Docker using `docker load`.

You then run the image, with the configuration options of your own choosing. The websockets server within the container will run on port :28083, but you can bind this to any port on the host machine that you may choose.

Although everyone's own Docker environments will differ, and you are at your own discretion to run the image however you may wish to, an example `docker run` command could be:

`docker run -p 28083:28083 --init --rm -v /path/to/harman/binary/ppdeploy/ppfp/:/flash localhost/ppfp_bridge:<version> --unsafe-dev-config`

Here, we are using a few flags:

- `-p 28083:28083` simply binds the host port :28083 to the container port :28083.
- `--init` will kill any zombie processes left behind after the container is stopped.
- `--rm` will remove the container after it is stopped.
- `-v /path/to/harman/binary/ppdeploy/ppfp/:/flash` is the **most important** flag in the command. To run the Native Bridge, you need to mount a volume with the Harman provided `libHCSFP.so` file inside the container at `/flash`.

Finally, we just run the latest build of the bridge that has been shipped, and loaded into docker.

From version 45, the bridge takes one of two options after the image name:

- `--unsafe-dev-config` starts a bridge for development and testing. It accepts every connection without a token, uses `"landlock": "lax"` and the defaults for every other setting, and logs an `unsafe_dev_config` warning at startup. Never use it for a bridge that others can reach.
- `--config <file>` starts a bridge set up by a configuration file, as described in the next section. Use it for every real deployment.

## What can I set in the configuration file?

The configuration file is a JSON object. Mount it into the container and pass its path with `--config`:

```sh
docker run -p 28083:28083 --init --rm \
  -v /path/to/harman/binary/ppdeploy/ppfp/:/flash \
  -v /path/to/bridge.json:/etc/bridge/config.json:ro \
  localhost/ppfp_bridge:<version> --config /etc/bridge/config.json
```

A minimal file only states how connections are authorized:

```json
{
	"auth": "none"
}
```

These are all the settings:

| Setting              | Value                                                                                                                                                                                       | Default                               |
| -------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------- |
| `auth`               | `"hmac-sha256"` to require a token on every connection, or `"none"` to accept every connection. See [restricting who can connect](#how-do-i-restrict-who-can-connect-to-the-native-bridge). | Required                              |
| `keyFile`            | The path of the file that holds the token key.                                                                                                                                              | Required with `"auth": "hmac-sha256"` |
| `port`               | The TCP port the bridge listens on, inside the container.                                                                                                                                   | `28083`                               |
| `landlock`           | `"strict"`, `"lax"` or `"none"`. See [isolating sessions](#how-are-sessions-isolated-from-each-other).                                                                                      | `"strict"`                            |
| `maxSessions`        | How many connections are served at the same time. Further connections are rejected with HTTP status 503.                                                                                    | No limit                              |
| `maxSessionSeconds`  | How long a connection may last before the bridge closes it.                                                                                                                                 | No limit                              |
| `idleTimeoutSeconds` | How long a connection may go without any message from the browser, which in practice means without user activity, before the bridge closes it.                                              | No limit                              |
| `maxPayloadBytes`    | The largest WebSocket message the bridge accepts.                                                                                                                                           | `104857600` (100 MiB)                 |
| `compression`        | `true` or `false`: whether WebSocket messages are compressed.                                                                                                                               | `true`                                |
| `maxLogValueLength`  | How many characters the log keeps of each value that comes from the client, such as header values and the Flash player's arguments.                                                         | `200`                                 |

`auth` has no default, so that a missing setting cannot silently leave the bridge open. For the same reason the bridge does not start when the file has a setting it does not know or an invalid value: it logs a `config_invalid` event with the reason and exits.

The limits are positive integers; leave a limit out of the file to have none. `keyFile` is only accepted together with `"auth": "hmac-sha256"`.

## How do I point CheerpX at the Native Bridge?

Once the Native Bridge is installed, you simply need to tell CheerpX to talk to the Websockets server with one simple flag in the ppInit function. This would make the initial integration:

`<script src="https://mydomain.com/cheerpx/pp.js"></script>`

`<script>window.onload = (event) => { ppInit() }</script>`

Simply become something that looks like this:

`<script src="https://mydomain.com/cheerpx/pp.js"></script>`

`<script>window.onload = (event) => { ppInit({ bridgeURL: "ws://myWebsocketServer.mydomain.com:28083" }) }</script>`

As long as the URL specified can be reached by CheerpX, your installation of CheerpX for Flash will now be talking to the Websocket server, and your performance should be massively improved.

## How do I restrict who can connect to the Native Bridge?

The browser of every end user must reach the Websockets server, so in most deployments anyone can connect to it. The Native Bridge can validate a token on every connection. We recommend enabling it for any bridge reachable from outside a trusted network.

### Start the bridge with a key

Choose a long random secret, the **key**, and save it in a file. Set `auth` and `keyFile` in the configuration file:

```json
{
	"auth": "hmac-sha256",
	"keyFile": "/etc/bridge/key"
}
```

Then mount both files into the container:

```sh
docker run -p 28083:28083 --init --rm \
  -v /path/to/harman/binary/ppdeploy/ppfp/:/flash \
  -v /path/to/bridge.json:/etc/bridge/config.json:ro \
  -v /path/to/bridge.key:/etc/bridge/key:ro \
  localhost/ppfp_bridge:<version> --config /etc/bridge/config.json
```

A newline at the end of the key file is not part of the key. Do not put the key file inside the folder mounted at `/flash`: the Flash players can read that folder.

With `"auth": "none"`, the bridge accepts every connection and its `start` log event has the level `warn`.

### Generate a token on your server

When your server renders a page that uses the bridge, it generates a short-lived **token** from the key:

1. Pick an expiry time, as Unix seconds, a few minutes in the future.
2. Compute the HMAC-SHA256 of the string `v1.<expiry>`, with the expiry written in decimal, using the key.
3. Encode the result in lowercase hexadecimal.
4. The token is `v1.<expiry>.<hmac>`.

For example, in JavaScript, using the Web Crypto API available in browsers, Node.js 19+, Deno, Bun and Cloudflare Workers:

```js
async function bridgeToken(key, validForSeconds = 300) {
	const enc = new TextEncoder();
	const payload = `v1.${Math.floor(Date.now() / 1000) + validForSeconds}`;
	const hmacKey = await crypto.subtle.importKey(
		"raw",
		enc.encode(key),
		{ name: "HMAC", hash: "SHA-256" },
		false,
		["sign"]
	);
	const mac = new Uint8Array(
		await crypto.subtle.sign("HMAC", hmacKey, enc.encode(payload))
	);
	const hex = Array.from(mac, (b) => b.toString(16).padStart(2, "0")).join("");
	return `${payload}.${hex}`;
}
```

Or in Python:

```python
import hashlib, hmac, time

def bridge_token(key: str, valid_for_seconds: int = 300) -> str:
    payload = f"v1.{int(time.time()) + valid_for_seconds}"
    mac = hmac.new(key.encode(), payload.encode(), hashlib.sha256).hexdigest()
    return f"{payload}.{mac}"
```

### Pass the token to CheerpX

Add the token to `bridgeURL` as the `token` query parameter:

`<script>window.onload = (event) => { ppInit({ bridgeURL: "wss://myWebsocketServer.mydomain.com/?token=TOKEN_FROM_YOUR_SERVER" }) }</script>`

The bridge checks the token only when the connection opens, so a token only needs to stay valid until the page has loaded the Flash content. Your server chooses the expiry, so you can make tokens as short-lived as you like. Connections with a missing, invalid or expired token are rejected with HTTP status 403.

## How do I run the Native Bridge with the least privileges?

From version 43, the Native Bridge can run under an unprivileged user in the container.
Here is an example of a minimally privileged setup:

```sh
docker run --init --rm \
  -p 28083:28083 \
  --user 65534:65534 \
  --read-only -v /tmp \
  --cap-drop=ALL --security-opt=no-new-privileges \
  -v /path/to/harman/binary/ppdeploy/ppfp/:/flash:ro \
  -v /path/to/bridge.json:/etc/bridge/config.json:ro \
  -v /path/to/bridge.key:/etc/bridge/key:ro \
  localhost/ppfp_bridge:<version> --config /etc/bridge/config.json
```

Compared with the basic command, these flags:

- `--user 65534:65534` runs the bridge and every Flash player as the unprivileged user `nobody` instead of root.
- `--read-only -v /tmp` makes the image's file system read-only, except `/tmp`.
- `--cap-drop=ALL` removes all Linux capabilities; the bridge needs none, as long as `port` is 1024 or higher.
- `--security-opt=no-new-privileges` prevents any process in the container from gaining privileges.
- `:ro` mounts the folder with `libHCSFP.so`, the configuration file and the key file read-only. The user `nobody` must be able to read all three.

## How are sessions isolated from each other?

Every connection gets its own Flash player process and its own temporary folder, and the bridge only lets a session's own player attach to that session.

From version 45, each player also confines itself with [Landlock](https://docs.kernel.org/userspace-api/landlock.html), a Linux security feature that needs no privileges, before it loads any Flash content. A confined player:

- can write only to its own session's temporary folder, and so cannot read or change the files of another session;
- can read only the player's own files, the folder mounted at `/flash` and the system libraries, and so cannot read the configuration file or the key file;
- cannot open or accept TCP connections;
- cannot inspect or signal the bridge or the other players.

The `landlock` setting chooses what happens when Landlock is not available:

- `"strict"`, the default: the bridge does not start.
- `"lax"`: players are confined where Landlock is available, and run unconfined, with a warning in the log, where it is not.
- `"none"`: players are never confined.

Landlock needs:

- Linux 5.13 or later for the file restrictions, 6.7 or later for the TCP restriction and 6.12 or later for the signal restriction. On an older kernel the player applies the restrictions the kernel supports.
- Docker 20.10.18 or later. Earlier versions block Landlock in their default seccomp profile; with them, use a seccomp profile that allows the `landlock_create_ruleset`, `landlock_add_rule` and `landlock_restrict_self` system calls.

The `start` log event reports the kernel's Landlock version as `landlockAbi`; `0` means that Landlock is not available.

---

To read more about Docker, take a look at their official docs [here](https://docs.docker.com/).

To read more about Websockets, take a look at Mozilla's documentation [here](https://developer.mozilla.org/en-US/docs/Web/API/WebSockets_API).
