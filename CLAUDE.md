# CLAUDE.md

Developer guide for AI-assisted work on WattBox Controller.

## Project overview

A command-line tool that switches one outlet of a WattBox power controller on, off, or
resets it, over the device's own web interface. One Python script, using requests and
python-dotenv. It is run by hand or by whatever calls it; nothing is deployed.

## Repository layout

Everything is in `wattbox_controller.py`. `.env.example` lists the variables it reads.

## Running locally

```bash
python3 -m venv venv && . venv/bin/activate
pip install -r requirements.txt
cp .env.example .env                              # then fill it in
python wattbox_controller.py --help               # contacts nothing
python wattbox_controller.py -o 3 -a reset -v     # really switches outlet 3
```

There are no tests. Every run other than `--help` acts on a real device, so don't run it
to check a change unless the user has said which outlet is safe.

## Architecture

1. `load_dotenv()` runs at import, before argparse reads its defaults from the environment.
2. An unauthenticated `GET /main` finds out two things: whether the device redirects to
   HTTPS (the base URL is switched if so), and whether it wants Digest or Basic auth.
3. An authenticated `GET /main` proves the login works.
4. `GET /outlet/<on|off|reset>?o=<n>` performs the action.

The exit status is 0 on success and 1 on any failure, with the reason on stderr.

## Key conventions

- **Command line, then environment, then `.env`, then built-in defaults.**
  `load_dotenv()` is called without `override`, so a variable already set in the
  environment beats the one in `.env`.
- **TLS certificates are not verified.** The device's certificate is self-signed and it is
  reached on the LAN, so there is nothing to verify it against. Don't reuse the session
  for any other host.
- **The default action is `off`.** With `WATTBOX_OUTLET` set, running the script with no
  arguments switches that outlet off.

## Common tasks

### Add an option

1. Add the argument in `main()`, with its default read from a `WATTBOX_*` variable.
2. Name the variable in the parser's epilog, `.env.example` and `README.md`.

## Environment variables

`.env.example` lists every variable, each with a comment saying what it does.

## Deployment

None. This is a command-line tool with no service, container or database, so the
`rw-coding-compliance` standard's `setup.sh` and `deploy.sh` rules don't apply.
