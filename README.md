![image](https://embassy.hackclub.com/api/images/thumbnails/cmw57qer6007q01ckfsdc39f8/319a142bba42479b9951448780930ab2.webp)

# sonion

A recreation of the World Wide Web (WWW), with its own protocol (`sonion://`), domains (TLDs like `.son`, `.rizz` etc.), server, registry and browser to tie it all together. 

Inspired by [gurted.com](https://gurted.com).

> [!IMPORTANT]
> The server running this has been shut down due to compute limitations. If you're interested in the project, feel free to host the server and connect to it by changing the server URL in the browser and CLI. Refer to the docs for more information.


## Features

- **a protocol**, with HTTP-ish requests over TLS 1.3 on port 6767.
- **a server**, which serves a folder or sits in front of your own app with `--proxy` (for apps like forums, APIs etc.)
- **a registry**, just grab a domain and point it at your server.
- **a browser**, with tabs, history, bookmarks, downloads, devtools and the normal stuff.
- **a cli**, with `sonion` command for all of the above.

## How To Install

### `sonion` CLI: 

To install the CLI on your computer, run: 

1. For Linux/MacOS:
```sh
curl -fsSL https://raw.githubusercontent.com/redac1ed/sonion/main/install.sh | sh
```

2. For Windows: 
```powershell
irm https://raw.githubusercontent.com/redac1ed/sonion/main/install.ps1 | iex
```

### Sonion Browser

Go over to the [latest release page](https://github.com/redac1ed/sonion/releases/latest) and select the build according to your OS: 

- **Windows**: `sonion-browser-x86_64-pc-windows-msvc.zip`.
- **MacOS**:  `sonion-browser-aarch64-apple-darwin.zip` (Apple Silicon) or `x86_64` (Intel).
- **Linux**: `sonion-browser-x86_64-unknown-linux-gnu.tar.gz`. 

Just unzip the download and open the respective build.

> [!NOTE]
> The Linux build needs WebKitGTK, install by `sudo apt install libwebkit2gtk-4.1-0`. Also, the Linux and Mac builds are **EXPERIMENTAL**, and may have bugs in them.

## Host A Site

On your server, run: 

```sh
sonion cert --host <your ip> --out ./certs
sonion serve --root ./my-site --cert certs/cert.pem --key certs/key.pem

sonion register --username you --password "something long"
sonion login --username you --password "something long"
sonion put-domain yourdomain.son --api-key <key> --endpoints <your ip>:6767 --cert certs/cert.pem
```

After that, navigate to `sonion://yourdomain.son`.

>[!NOTE]
> For a backend (e.g. an API, forum), run it on localhost and add `--proxy 127.0.0.1:3000` to `serve`.

## Documentation

For more information about how to run your site, check out the [docs](https://redac1ed.github.io/sonion/docs).

## License

MIT License.

## Credits

I used these sites for the demos on the protocol:

- **2048**: https://github.com/gabrielecirulli/2048
- **Hextris**: https://github.com/Hextris/hextris
- **A Dark Room**: https://github.com/doublespeakgames/adarkroom
- **Astray**: https://github.com/wwwtyro/Astray
- **JS Paint**: https://github.com/1j01/jspaint

