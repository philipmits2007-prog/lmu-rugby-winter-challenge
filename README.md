# LMU Rugby Winter Challenge | Launch edition

A Node.js 22 + PostgreSQL app in production; SQLite for local tests. Single-server shared database, private image storage, password-based accounts, server-scored points, role-gated APIs, auto-refresh every 15 seconds on ranking screens. Uses pg for production database access. This package is not deployed yet.

## Run locally
Install Node 22.13 or newer. In a terminal inside this folder:

```sh
BOARD_EMAIL='your-board-email@example.com' BOARD_PASSWORD='replace-with-a-long-random-password' npm start
```

Visit http://localhost:3000. Change the initial password immediately. The database is saved under `data/`. Do not commit it or share its contents.

## Publish on Render
1. Create a private Git repository containing this folder's files (including render.yaml). Do not commit any credentials or data.
2. In Render, create a Blueprint from the repository. The included blueprint requests a free web service and free PostgreSQL database (1 GB, expires after 30 days). Keep one instance; export results before the database expires.
3. Enter your real `BOARD_EMAIL` and a unique random `BOARD_PASSWORD` (at least 12 characters) as secret environment variables when prompted. Do not paste these into source code. Deploy and open the generated HTTPS URL. Share only the URL, not credentials. Change the first password; the environment values are only used for initial bootstrap on an empty database.
4. In Team setup, create teams and individually issue player, captain and board accounts with unique temporary passwords. Send credentials privately. Every account must change the initial password. Assign a team to any board member who also competes. Do not grant E-Board privileges to ordinary captains.
5. Confirm dates and scoring in Settings. Verify the service retains data after a restart before inviting players. Free PostgreSQL has no managed backups; export scores regularly and retain an approved backup of competition data. Review privacy practices with the club. Test on real phones and HTTPS before launch.

## Defaults and decisions
- Start December 18, 2026 (editable). Last workout January 5, 2027. Blackout December 30 through January 5, Pacific time. January 6 is earliest reveal date; board must explicitly publish after reviewing all pending records. Blackout persists until then.
- Players and captains see only their own logs and progress during blackout; team and individual standings, other players' photos, reviews, and export are server-gated. Before blackout captains may review their own team's other members. Board reviews all submissions during blackout.
- 5 training points/day; one entry/category/day; weekly bonus categories once per Monday–Sunday week; recruit bonus per referral. Evidence required by default (configurable); only approved submissions earn points. Board and authorized captains manually verify evidence, not automated image authentication.
- Weekly target is 10 approved training points, prorated upward to a whole point for partial Monday–Sunday weeks. Team reward is 20 points after the competition ends, if every assigned member meets every weekly target. Team ranking is (approved points + reward)/team size. Exact ties share the same score; table order is alphabetical for ties.
- The end of competition closes new submissions, but reviews remain possible until publication. Publication freezes scoring, settings and roster changes. Passwords are scrypt-hashed; cookie sessions are HttpOnly/SameSite and Secure in production. No public self-registration; admin resets passwords. Evidence stored inside the database and served via authenticated routes.

## Tests and remaining launch checks
Run `npm test` for local HTTP integration checks. This is not an independent security audit; before launch verify HTTPS, session behavior, backup/restore, actual device uploads, and hosting limits. Live updates use polling, not WebSockets. The website does not send email, integrate with Strava, or verify that evidence is authentic automatically. Personal workout information should not be uploaded without consent; users should crop sensitive information.
