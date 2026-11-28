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
