# Efe Relay

The relay behind [Efe](https://efe.sh)'s remote access. It lets a browser you paired (your
phone, another computer) reach the Efe running on your own computer. Run it on your own
server and your remote access traffic never goes through ours.

```
browser ──TLS for <device>.remote.example.com──► efe-relay ◄──wss (outgoing)── Efe on your computer
                                                 passes the TLS on unopened      TLS ends here
```

- Efe on your computer connects out to the relay. Nothing on your computer listens on
  the internet.
- The relay reads only the name the browser asks for, and passes the browser's encrypted
  bytes to that computer. Each computer gets its own Let's Encrypt certificate, so TLS
  ends on your computer, not on the relay.
- Only Efe apps that know your join password can use your relay.
- It stores no content. It logs a device id when a computer connects and disconnects.

## Requirements

- A Linux server (x86_64 or arm64) with ports 443 and 80 reachable by your browsers.
- A domain for the relay, for example `remote.example.com`. Use a domain of its own, not
  a subdomain of your main website.

## Install

1. **Download** the binary for your server from
   [Releases](https://github.com/efe-sh/relay/releases) and check it:

   ```
   curl -LO https://github.com/efe-sh/relay/releases/latest/download/efe-relay-linux-x86_64
   curl -LO https://github.com/efe-sh/relay/releases/latest/download/efe-relay-linux-x86_64.sha256
   sha256sum -c efe-relay-linux-x86_64.sha256
   sudo install -m 755 efe-relay-linux-x86_64 /usr/local/bin/efe-relay
   ```

   On arm64 use `efe-relay-linux-arm64`.

2. **DNS:** point `remote.example.com` and `*.remote.example.com` at the server (A /
   AAAA). No proxy or CDN in front (on Cloudflare: "DNS only").

3. **A user and a join password:**

   ```
   sudo useradd --system efe && sudo mkdir -p /var/lib/efe/acme && sudo chown -R efe /var/lib/efe
   sudo mkdir -p /etc/efe-relay
   openssl rand -base64 32 | sudo tee /etc/efe-relay/join-token >/dev/null
   sudo chown root:efe /etc/efe-relay/join-token && sudo chmod 640 /etc/efe-relay/join-token
   ```

4. **A certificate for the relay's own name:**

   ```
   sudo certbot certonly --standalone -d remote.example.com
   sudo setfacl -R -m u:efe:rX /etc/letsencrypt/live /etc/letsencrypt/archive
   ```

   For renewals once the relay runs, switch to `certbot certonly --webroot -w
   /var/lib/efe/acme -d remote.example.com`. The relay picks up renewed files without a
   restart.

5. **Run it** with systemd. Replace `remote.example.com` in
   [`deploy/efe-relay.service`](deploy/efe-relay.service) with your domain, then:

   ```
   sudo cp deploy/efe-relay.service /etc/systemd/system/
   sudo systemctl enable --now efe-relay
   ```

6. **Connect Efe:**

   - Each user: Settings → Remote access → Relay server: `https://remote.example.com`
     and the join password → Use.
   - Every computer at once: a `relay.toml`

     ```toml
     url = "https://remote.example.com"
     join_token = "<the join password>"
     ```

     in `/Library/Application Support/Efe/` (macOS), `%ProgramData%\Efe\` (Windows) or
     `/etc/efe/` (Linux). It wins over Settings. Keep the file readable only by the
     computer's users.

   Efe then gets its own certificate through the relay and shows the pairing QR code.

Let's Encrypt allows 50 certificates per registered domain a week. For many users, put
the relay's domain on the [Public Suffix List](https://publicsuffix.org/).

## Options

```
efe-relay --base remote.example.com --tls 0.0.0.0:443 --http 0.0.0.0:80 \
          --cert /etc/letsencrypt/live/remote.example.com/fullchain.pem \
          --key /etc/letsencrypt/live/remote.example.com/privkey.pem \
          --acme-webroot /var/lib/efe/acme \
          --secrets /var/lib/efe/devices.json \
          --join-token-file /etc/efe-relay/join-token
```

| Option | |
|---|---|
| `--base` | The relay's domain. Computers get `<device>.<base>`. |
| `--tls` | Where browsers and Efe apps connect (443). |
| `--http` | Port 80, for Let's Encrypt checks. Everything else goes to https. |
| `--cert`, `--key` | The relay's own certificate (PEM). Reloaded when the files change. |
| `--acme-webroot` | The folder certbot `--webroot` writes to. |
| `--secrets` | Remembers which device id belongs to which computer (hashes only). |
| `--join-token-file` | The join password file (16+ characters). `EFE_RELAY_JOIN_TOKEN` also works. |
| `--wildcard-cert`, `--wildcard-key` | Optional `*.<base>` certificate. The relay then answers TLS itself for a computer that has no certificate yet and for local apps, so nobody is locked out. That traffic is readable on the relay. Leave it out if you prefer end to end only. |
| `--agent`, `--browser` | Running behind your own TLS proxy instead, see [`deploy/nginx.conf`](deploy/nginx.conf). Not end to end. |

Logging follows `RUST_LOG` (default `efe_relay=info`).

## Try it locally

```
efe-relay --base localhost --agent same --browser 127.0.0.1:8790
```

In Efe: Settings → Remote access → Relay server → `http://localhost:8790`. Your computer
is then at `http://<device>.localhost:8790`.

## Help

Questions, or want us to run it for you: enterprise@efe.sh. Security issues:
security@efe.sh.

## License

Free to use on your own servers, under the [Efe Relay License](LICENSE). Third-party
components and their licenses: [THIRD-PARTY-NOTICES](THIRD-PARTY-NOTICES).
