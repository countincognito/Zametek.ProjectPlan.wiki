Every time you run [[zpp|Command-line]], most of the time is spent starting up rather than doing any work. If you run it often - from a build, a script, or another tool - you can start it once as a server and send your runs to it instead. A plan that takes a fresh `zpp` around three quarters of a second can come back from a server that is already running in a few hundredths.

A run on a server gives exactly what the same run would give on its own: the same printed text, the same files, and the same exit code.

## Starting the Server

```bash
zpp serve
```

The server listens on `http://localhost:9770`, which only programs on the same computer can reach. It takes a few seconds to warm up when it starts, and then waits for work. Press `Ctrl+C` to stop it; it lets any run in progress finish first.

`zpp serve --help` lists its options.

## Sending Runs to the Server

Add `--server` to any `zpp` command to have the server do the work:

```bash
zpp --input MyExample.zpp --gantt-directory ./out --gantt-size 1600:900 --server http://localhost:9770
```

Everything else about the command stays the same. `zpp` sends the plan to the server, and when the answer comes back it prints the metrics and writes the files exactly where you asked for them.

To use a server for every run without typing `--server` each time, set the `ZPP_SERVER` environment variable to its address. `--local` then overrides it for a single run and does the work on your own computer.

A few things to be aware of:

* A Microsoft Project file cannot be sent to a server, which only imports Excel workbooks. Import it with `zpp` on its own.
* If the server is busy, `zpp` waits and tries again for up to two minutes.
* If the server cannot run the job at all - it cannot be reached, it refuses the request, or it stays busy - `zpp` explains why and exits with code `5`.
* The server will not accept `--compile-timeout 0`, as it always limits how long a compilation may take.
* `zpp` works out how long to wait for an answer from the server's own limits. To set the wait yourself, use `--server-timeout` with a number of milliseconds (`0` waits for ever). A run that gives up this way also exits with code `5`.
* During a long [[simulation|Schedule-simulation]], `--verbose` shows how many iterations the server has completed.
* Numbers and dates in the results are formatted the way the *server's* computer formats them, and times come from its clock unless you give `--now`.

A server with no API key only takes requests from programs on its own computer, and it turns away anything sent by a web page in a browser, so that a page you happen to visit cannot hand it work. If you put a proxy in front of such a server, tell the server the name the proxy uses with `--allow-host`.

## Sharing a Server with Other Computers

By default nothing outside the server's own computer can reach it. To open it up, give it an address to listen on, a certificate, and an API key:

```bash
zpp serve --listen https://0.0.0.0:9771 --certificate server.pfx --api-key-file /etc/zpp/api-key
```

* `--listen` - the address to listen on. Give it more than once to listen on several.
* `--certificate` - the certificate for an `https` address (a `.pfx`, `.p12`, `.pem` or `.crt` file).
* `--api-key-file` - a file holding the key that every request must present. It can also be supplied in the `ZPP_API_KEY` environment variable. The key must be at least 32 characters long.

The server protects you from the common mistakes: it refuses to start if other computers could reach it without a key, and it refuses to send keys and plans unencrypted over plain `http` beyond its own computer.

On the other side, `zpp` reads the key from `ZPP_API_KEY`, or from a file given with `--api-key-file`. The key is never typed on the command line itself, where other users of the computer could see it. `zpp` also refuses to send the key over plain `http` to another computer, where anything on the way could read it; `--allow-key-over-http` overrides this if you are certain the route is safe.

## Using a Socket Instead of a Port

On a single computer, the server can listen on a Unix domain socket - a file that programs connect to - instead of a network port:

```bash
zpp serve --listen unix:/tmp/zpp.sock
zpp --input MyExample.zpp --server unix:/tmp/zpp.sock
```

This works on Windows too, using a Windows path such as `unix:C:\tmp\zpp.sock`. Only the user who started the server can connect to its socket, so no API key or certificate is needed.

## Limits

To stay responsive when several runs arrive at once, the server applies some limits. Each has an option to change it when the server is started:

* `--max-jobs` - how many runs it works on at once (by default, one per processor).
* `--max-queue` - how many more may wait their turn (by default, twice that).
* `--max-upload` - the largest request it accepts, in megabytes (`50`).
* `--max-chart-size` - the largest chart it will draw, as `<width>:<height>` (`5000:5000`).
* `--max-simulation-iterations` - the most iterations a simulation may have (`100000`).
* `--max-connections` - how many connections it keeps open at once (`100`, or more when it is set up for many jobs).
* `--job-timeout` - the longest a single run may take, in seconds (`120`).
* `--max-compile-timeout` - the longest compile timeout a run may ask for, in milliseconds (`60000`).

Simulations running at the same time share the computer's processors between them, which affects how long they take but never their results.

## Using the Server from Other Programs

Because the server speaks HTTP, any program can send it a plan and get back the metrics, charts and graphs - not just `zpp`. The full reference, with a step-by-step guide and sample plans, is kept with the source code:

* [Client-server quick start](https://github.com/countincognito/Zametek.ProjectPlan/blob/master/docs/CLIENT-SERVER-QUICK-START.md)
* [The zpp serve API](https://github.com/countincognito/Zametek.ProjectPlan/blob/master/docs/API.md)

The server also publishes the JSON Schema of a projectplan.net file at `/v1/schemas/project`, so a program can check a plan before sending it (see [[Inputs|Inputs]]). Like the health checks, this needs no API key.

For more details see:

* [[Command line|Command-line]]
* [[Schedule simulation|Schedule-simulation]]
* [[Quick start|Quick-start]]
