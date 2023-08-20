After cloning the repository you still need to do some setup to start local development. The database has to be set up and you need to find a way to log into your local application. Create a file for your local environment variables in the main directory called "_.env.local_". You will put your local configuration there. 

# Database setup

As Prisma does not support changing database providers between environments your local database needs to be PostgreSQL. As an experienced user of PostgreSQL you can use your preferred solution for that but as PostgreSQL is a comparatively lightweight application you may choose to go with a simple local installation. Follow the [official installation instructions](https://www.postgresql.org/).

You should at least create a second database for the shadow database. In the examples below the main database is called _postgres_ (the default database present initially) and _postgres_shadow_. Then fill the three environment variables _DATABASE_URL_, _DIRECT_URL_ and _SHADOW_DATABASE_URL_. For local development _DATABASE_URL_ and _DIRECT_URL_ may be the same. You need to input a complete PostgreSQL connection URL for your local main database, eg. `postgresql://postgres:[your password]@localhost:5432/postgres?connection_limit=1`. Do the same for the _SHADOW_DATABASE_URL_ and your secondary shadow database, eg. `postgresql://postgres:[your password]@localhost:5432/postgres_shadow?connection_limit=1`.

When everything is set up you should be able to run the Prisma migrations with `npm run "prisma migrate"`. If anything goes wrong during this step please double check your PostgreSQL database is available and your connection strings are correct and refer to the [Prisma documentation](https://www.prisma.io/) before creating an issue.

# Running the application

You can start the local development server with `npm run dev`. The console should inform you of the server running and reachable on http://localhost:3000. As currently most of Meeple Party isn't open to the public and there is no easy way to create a local user you won't be able to open anything but the front page.

# Login and user rights

First you have to find a way to log in to your local application. It's possible to set up the social logins for local development, please refer to the [NextAuth.js documentation](https://next-auth.js.org/providers/) if you would like to do so. Alternatively you may set up an SMTP server to send you a magic link. You may use a server of your choice, a local server provided by you or use a dedicated development server provider like [debugmail.io](https://debugmail.io/). You can then send login using your (or any) e-mail address.

Afterwards you need to make sure that your local user has the necessary feature flags set. The only feature flag currenty in use is _show_app_ to see anything other than the front page. You need to your editor your database directly (through your favourite PostgreSQL client or using [https://www.prisma.io/studio](Prisma Studio)). Add a feature flag called _show_app_ to the table _FeatureFlag_ and assign it to all roles (ADMIN, FRIENDS_FAMILY, USER and PREMIUM).

You should now be able to log in to your local Meeple Party and start developing!