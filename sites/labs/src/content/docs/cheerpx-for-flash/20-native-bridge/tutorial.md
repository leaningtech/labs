---
title: Native Bridge tutorial
---

When CheerpX has a performance drop off too large for a customer, we will offer our Native Bridge extension. To read more about the Native Bridge, read our [feature page](/cheerpx-for-flash/native-bridge).

# Setup the image

Download the Native Bridge image from the link we provide. This is shipped as a .tar file, and should be less than 100MB.

Once you have the bridge downloaded, load it in to Docker using `docker load`.

<p align="center"><img src="https://leaningtech.com/wp-content/uploads/2021/04/docker_load.png" width="700"></p>

# Run the image

Run the image while ensuring to mount the `ppfp/` volume to `/flash`. The location of your hosted `ppfp/` folder can be directly referenced from where you are hosting CheerpX, or copied to another location for easier access. Depending on your machine, this could differ greatly, but for this tutorial, we will run the container using the following run command:

    docker run -p 28083:28083 --init --rm -v /mnt/c/xampp/htdocs/cheerpx/ppdeploy/ppfp/:/flash localhost/ppfp_bridge:<version> --unsafe-dev-config

The flags that we have set are:

- `-p 28083:28083` - This binds the host machine port 28083 to the container port 28083.
- `--init` - This removes any zombie processes after the bridge has been killed.
- `--rm` - This removes the container after the bridge has been killed.
- `-v ...` - This mount our locally hosted ppfp folder to the /flash directory within the container.
- `--unsafe-dev-config` - This starts the bridge with settings meant for development only.

For more information about `docker run`, read the official [Docker docs](https://docs.docker.com/engine/reference/run/).

This tutorial runs the bridge with `--unsafe-dev-config`, so anyone who can reach port 28083 can connect to it. For a real deployment, start the bridge with a [configuration file](/cheerpx-for-flash/native-bridge#what-can-i-set-in-the-configuration-file). For one reachable from outside a trusted network, also set a key and pass a token from your server, as described in [restricting who can connect](/cheerpx-for-flash/native-bridge#how-do-i-restrict-who-can-connect-to-the-native-bridge). It also runs the bridge as root; for production, see [running the Native Bridge with the least privileges](/cheerpx-for-flash/native-bridge#how-do-i-run-the-native-bridge-with-the-least-privileges).

Our Websockets server should now be running on port :28083:

<p align="center"><img src="https://leaningtech.com/wp-content/uploads/2021/04/bridge_running.png" width="700"></p>

# Configure CheerpX to use the bridge

We now simply need to add a single flag to our `ppInit` function, to tell it to talk to the bridge. This flag is:

    {bridgeURL: "ws://localhost:28083" }

So our HTML from our tutorial would be updated to now look like:

```html
<!doctype html>
<html lang="en">
	<head>
		<meta charset="utf-8" />
		<title>CheerpX - Flash Demo</title>
		<script src="./ppdeploy/pp.js"></script>
		<script>
			window.onload = (event) => {
				ppInit({ bridgeURL: "ws://localhost:28083" });
			};
		</script>
	</head>

	<body>
		<embed src="./alien_hominid.swf" width="600" height="600" />
	</body>
</html>
```

In scenarios where you are hosting the native bridge on an external server, make sure you point the bridgeURL to the correct location.

In scenarios where you are injecting CheerpX on the page via the Chrome extension, find the ppInit() function within the inject.js file, and add the bridgeURL there, as necessary.

Also, if the website is served through HTTPS (which it usually is), you should use a reverse proxy for the websocket and add https support there. In this case, change "ws://" into "wss://". For how to do it with nginx, take a look at the [NGINX docs](http://nginx.org/en/docs/http/websocket.html).

# The End!

And that's it! You should now see dramatic performance improvements on your Flash content.
