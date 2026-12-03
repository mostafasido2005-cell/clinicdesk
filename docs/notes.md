# Technical Notes

## Biggest Docker problem and how I solved it

After containerizing ClinicDesk (PHP 8.2 + Apache and MariaDB), the app ran
correctly, but every user's profile picture appeared broken in the navbar and
sidebar (only the "Avatar" alt text was shown).

**Investigation:** I searched the PHP code for `default-avatar` and found
nothing. The database query showed that all 8 users had
`avatar = 'default-avatar.png'`, which comes from the seed file
`docker/db/init.sql`. The navbar renders an `<img>` whenever the avatar column
is not empty, but the file did not exist in `public/uploads/avatars/`.

**Solution:**
1. Added a real `default-avatar.png` to `src/public/uploads/avatars/`.
2. Created the upload folder in the Dockerfile (`mkdir -p` + `chown www-data`)
   so avatar uploads work.
3. Added a named volume (`avatars`) in `docker-compose.yml` so uploaded images
   survive container rebuilds.
4. Updated `.gitignore` to ignore user uploads but keep `.gitkeep` and the
   default avatar.
5. Because a named volume is only populated from the image when it is first
   created, I removed the old empty volume once (`docker volume rm`) and
   rebuilt. I avoided `docker compose down -v` so the database was not deleted.

I also had a failed build caused by an interrupted image download (EOF from
the registry). Retrying the build fixed it.

## Most important Git/GitHub lesson

Ignore rules need care: ignoring a whole folder (`avatars/*`) also hides files
that must be tracked, so I used negation rules (`!default-avatar.png`) to keep
the required files. I also learned to write commits that describe real
progress (`fix:`, `docs:`, `docker:`) and to check `git status` before
committing so I know exactly what is being added.

---

# Assignment #3 - Deploying to a VPS

## Challenges and how I solved them

1. **The recommended provider did not open.** The Claw Cloud site was not
   reachable from my network, and I do not have a university email or a
   bank card for the other free tiers (Azure for Students, Oracle, AWS). I also
   found that Play with Docker had been shut down (its page shows a deprecation
   notice for 1 March 2026). I chose **iximiuz Labs** (Docker Playground)
   because it opens in the browser and has Docker preinstalled. Its limitation
   is that sessions are temporary and it is not a permanent VPS, so the public
   URL only works while the session is running.

2. **Pasting commands into the browser terminal added strange characters**
   (`^[[200~` before the command and a `~` after it), which caused
   `command not found`. Fixed by disabling bracketed paste with
   `bind 'set enable-bracketed-paste off'`. I also made a mistake typing `Docker`
   with a capital letter; Linux commands are case-sensitive.

3. **TLS error when exposing the port.** I first exposed port 80 with HTTPS
   turned on and got `TLS_error ... WRONG_VERSION_NUMBER`. Apache in my
   container serves plain HTTP, so the proxy must not use TLS to talk to it.
   Exposing the port again with HTTPS off fixed it.

4. **Login redirected to `localhost`.** After signing in on the public URL the
   browser jumped to `http://localhost/clinicdesk/...`. The cause was
   `BASE_URL` hard-coded as `http://localhost/clinicdesk` in
   `src/config/config.php`, which every redirect uses. I changed it to build the
   URL from the request (`HTTP_X_FORWARDED_PROTO`/`HTTPS` and `HTTP_HOST`),
   committed the fix to GitHub, and cloned the repository again on the server.
   It still falls back to `localhost` when run locally.

5. **The session expired.** The playground stopped after its time limit, which
   removed the server and the public link. I restarted it and repeated the
   steps from the clone, which only took a few minutes because everything was
   already scripted.

## What I learned
Deploying is not the same as running locally: hard-coded hostnames, ports and
protocols break behind a proxy, and a temporary server means documenting the
steps so they can be repeated quickly.
