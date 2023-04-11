After cloning the repository you still need to do some setup to start local development. The database has to be set up and you need to find a way to log into your local application. Create a file for your local environment variables in the main directory called "_.env.local_". You will put your local configuration there.

# Database setup

As Prisma does not support changing database providers between environments your local database needs to be PostgreSQL. As an experienced user of PostgreSQL you can use your preferred solution for that but as PostgreSQL is a comparatively lightweight application you may choose to go with a simple local installation. Follow the [official installation instructions](https://www.postgresql.org/).

You should at least create a second database for the shadow database. In the examples below the main database is called _postgres_ (the default database present initially) and _postgres_shadow_. Then fill the three environment variables _DATABASE_URL_, _DIRECT_URL_ and _SHADOW_DATABASE_URL_. For local development _DATABASE_URL_ and _DIRECT_URL_ may be the same. You need to input a complete PostgreSQL connection URL for your local main database, eg. `postgresql://postgres:[your password]@localhost:5432/postgres?connection_limit=1`. Do the same for the _SHADOW_DATABASE_URL_ and your secondary shadow database, eg. `postgresql://postgres:[your password]@localhost:5432/postgres_shadow?connection_limit=1`.

When everything is set up you should be able to run the Prisma migrations with `npm run "prisma migrate"`. If anything goes wrong during this step please double check your PostgreSQL database is available and your connection strings are correct and refer to the [Prisma documentation](https://www.prisma.io/) before creating an issue.

# Running the application

You can start the local development server with `npm run dev`. The console should inform you of the server running and reachable on http://localhost:3000. As currently most of Meeple Party isn't open to the public and there is no easy way to create a local user you won't be able to open anything but the front page.

# Login and user rights

First you have to find a way to log in to your local application. It's possible to set up the social logins for local development (and it's pretty easy for GitHub and a bit more involved for Google), please refer to the [NextAuth.js documentation](https://next-auth.js.org/providers/) if you would like to do so. Alternatively you may set up an e-mail to send you a magic link.

If you don't want to do either just log in using any e-mail address and take a look at the table _VerificationToken_ in your database. For inspecting your database you can use Prisma studio with `npm run "prisma studio"`. Even when Meeple Party is not able to actually send you a magic link it still generates the necessary token.

![image](https://user-images.githubusercontent.com/1454778/231186884-80566943-81d5-4ce5-ad91-afa80a8b3946.png)

You can use this token to log in by visiting `http://localhost:3000/api/auth/callback/email?callbackUrl=http%3A%2F%2Flocalhost%3A3000&token=[YOUR TOKEN]&email=[NAME]%40[URL]`. That last part is the e-mail address you used, the `%40` is the encoding for the @!

After you've logged in for the first time, thus creating a user, open your database once more and update the column _role_ in the table _User_ to the value _ADMIN_ to make yourself an administrator. Then add a row to the table _FeatureFlag_, set _name_ to "show_app" and assign it to the _roles_ "ADMIN", granting you access rights to the page on your local system.

![image](https://user-images.githubusercontent.com/1454778/231189773-417d644f-aa0c-4a4f-a34d-c0252f2d7639.png)
