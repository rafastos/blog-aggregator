# gator

gator is a Go command-line app for registering users, following RSS feeds, and browsing the latest posts from the feeds you follow.

## Requirements

You will need:

- Go 1.26.3 or newer
- PostgreSQL

The program reads its database connection string from a config file in your home directory, so you do not need to pass database settings on every run.

## Install the CLI

Install the command with go install:

```bash
go install github.com/rafastos/blog-aggregator@latest
```

After that, make sure your Go bin directory is on your PATH. On most systems, that is:

```bash
export PATH="$(go env GOPATH)/bin:$PATH"
```

The installed binary is named gator.

## Set Up PostgreSQL

Create a PostgreSQL database for the app, then apply the schema in sql/schema/ using your preferred migration tool.

The repository ships goose-formatted SQL migrations, so goose is a good fit if you already use it.

## Create the Config File

The app looks for a file named .gatorconfig.json in your home directory.

Create it with a database URL and an optional current user name:

```json
{
  "db_url": "postgres://postgres:password@localhost:5432/blog_aggregator?sslmode=disable",
  "current_user_name": ""
}
```

The important field is db_url. Update the host, port, database name, user, and password to match your local PostgreSQL setup.

## Run the Program

Once PostgreSQL is running and the schema has been applied, run the CLI directly:

```bash
gator <command> [args...]
```

If you run it without a command, it will print a usage error.

## Available Commands

- register <name> creates a new user and sets it as the current user.
- login <name> switches the current user to an existing user.
- users lists all users.
- addfeed <name> <url> creates a feed and follows it for the current user.
- feeds lists all feeds.
- follow <feed_url> follows an existing feed.
- following lists the feeds followed by the current user.
- unfollow <feed_url> stops following a feed.
- browse [limit] shows the most recent posts for the current user. The default limit is 2.
- agg <duration> starts the feed-collection worker loop. Example durations include 30s, 5m, and 1h.
- reset deletes all users from the database.

## Example Workflow

```bash
gator register rafastos
gator addfeed "TechCrunch" https://techcrunch.com/feed/
gator following
gator browse 10
```

The agg command is usually run in a separate terminal because it keeps collecting feeds on an interval until you stop it.