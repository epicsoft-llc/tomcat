# Changelog

All notable changes to this image.

This image has no version number of its own. Its version is the version it runs:
a tag is the tag of the official [tomcat](https://hub.docker.com/_/tomcat) image
it is built on, so `11.0-jre21` is Tomcat 11.0 on JRE 21.

Those tags move. Every one of them is rebuilt weekly and then holds a newer
Tomcat and a newer JRE than before, and a change from this file reaches a tag
with its next build. Which versions a particular image really holds is written
into the image:

```
docker image inspect --format '{{index .Config.Labels "image.tomcat.version"}}' epicsoft/tomcat:11.0-jre21
```

`image.java.version` says the same for the JRE, and
`org.opencontainers.image.base.digest` names the exact official image the build
came out of. Entries here are dated, because there is no number to give them.
Each date is also a git tag with a release on GitHub. New Tomcat and JRE
releases from the weekly build are summed up once a quarter, a fix rated
important or critical right away.

---

## 2026-12-25

The images hold Tomcat 11.0.30, 10.1.63 and 9.0.125 in every tag, which close the critical cluster issue the entry of
2026-11-28 left open and nine issues rated important.

### Security

- **Tomcat 11.0.30, 10.1.63 and 9.0.125** fix CVE-2026-133325, rated critical: a cluster that uses TLS-PSK with TLS 1.3
did not validate its peer. Cluster TLS-PSK no longer has to stay on TLS 1.2.
- **Nine issues rated important** in the same versions: CVE-2026-136989 (HTTP/2 stream closed during async processing
can mix up requests and responses), CVE-2026-135281 (AJP response mix-up), CVE-2026-135329 (AJP request smuggling),
CVE-2026-140028 (TLS-mode cluster accepts unauthenticated channel messages over UDP), CVE-2026-137115
(`AsyncContext.dispatch()` connection leak), and four that can exhaust connections or memory: CVE-2026-132614,
CVE-2026-133868 and CVE-2026-137918 (HTTP/2) and CVE-2026-135103 (h2c connection preface).

### Changed

- **The versions in the images** after the weekly build of 2026-12-13: Tomcat 11.0.30, 10.1.63 and 9.0.125; JRE
25.0.5.1, 21.0.13.1, 17.0.21.1 and 11.0.33.1, as the official images ship them.

---

## 2026-11-28

The weekly build of 2026-11-22 brought fixes rated important and higher, in the JRE as well as in Tomcat. Since then
every tag holds Tomcat 11.0.29, 10.1.62 or 9.0.124.

### Security

- **JRE 25.0.5.1, 21.0.13.1 and 17.0.21.1** fix CVE-2026-114938, rated 8.1: a heap overflow in the Base64 decoder of
the HotSpot JVM, reachable on x86-64 CPUs with AVX-512 VBMI. Java 11 is not affected.
- **Tomcat 11.0.29, 10.1.62 and 9.0.124** fix four issues rated important: CVE-2026-116600 (memory leak with the OWB
integration), CVE-2026-116830 (HTTP/2 checks the frame type before the size), CVE-2026-118028 (RewriteValve
`[F]`, `[G]` and `[R]` matches do not stop processing) and CVE-2026-121649 (ExpiresFilter removes an existing
`Cache-Control: private`).
- **These Tomcat versions are affected by CVE-2026-133325, rated critical:** a cluster that uses TLS-PSK with TLS 1.3
does not validate its peer. Tomcat 11.0.30, 10.1.63 and 9.0.125 fix it and reach the images with the first weekly
build after the official images ship them. Until then, cluster TLS-PSK belongs on TLS 1.2, as the Tomcat security
team advises.

### Changed

- **The versions in the images** after the weekly build of 2026-11-22: Tomcat 11.0.29, 10.1.62 and 9.0.124; JRE
25.0.5.1, 21.0.13.1, 17.0.21.1 and 11.0.33, as the official images ship them.

---

## 2026-11-19

### Security

- **The Ubuntu packages are upgraded when an image is built.** Until now every tag kept the package state of the
official image it was built on, and the official images are not rebuilt for every Ubuntu update: after the weekly
build of 2026-11-15, `10-jre17` and `9-jre11` still lacked the security updates for libc6 (`2.43-2ubuntu2.7`) and
perl-base from `resolute-security`. The Tomcat and JRE versions do not change with it, both come from the official
image.

---

## 2026-11-03

The quarterly summary of the weekly builds, due now for the fixes rated
important in it. Since the weekly build of 2026-11-01 every tag holds Tomcat
11.0.27, 10.1.61 or 9.0.123.

### Security

- **Tomcat 11.0.27, 10.1.61 and 9.0.123** (released 2026-10-12) fix two issues
rated important: CVE-2026-101356 (HTTP/2 request and response mix-up after an
error during async processing) and CVE-2026-101296 (JNDIRealm bind credential
validation fails open for non-GSSAPI SASL mechanisms). Tomcat 11.0.27 also fixes
CVE-2026-103119 (AJP response mix-up, important).
- **Tomcat 11.0.26, 10.1.60 and 9.0.122** (released 2026-09-15) reached the
images with the weekly builds after their release and were not named here yet.
They fix four issues rated important: CVE-2026-86350 (request header mix-up),
CVE-2026-78383 (AJP denial of service via a missing request body),
CVE-2026-77791 (denial of service through a busy wait on WebSocket close) and
CVE-2026-76183 (bypass of security constraints for WebSocket endpoints).

### Changed

- **The versions in the images** after the weekly build of 2026-11-01: Tomcat
11.0.27, 10.1.61 and 9.0.123; JRE 25.0.5, 21.0.13, 17.0.20.1 and 11.0.32.1, as
the official images ship them.

---

## 2026-10-18

A mirror on GitHub, and a pipeline that keeps its tokens out of the process
list. The image itself does not change.

### Added

- **A mirror on GitHub**: `github.com/epicsoft-llc/tomcat`. GitLab stays the
source, issues are welcome on both.

### Security

- **The pipeline keeps its tokens out of the process list.** The registry
logins passed them with `-p` and the upload of the Docker Hub description with
`-e NAME=value`, where every process on the runner could read them. They go in
over stdin and through the environment now.

### Changed

- The short description is the same text on Docker Hub, GitLab and GitHub, and
the image labels carry it too.
- README: current GitLab links, the GitHub mirror and a section on reporting
problems. The upload stops if the README ever exceeds the 25,000 characters
Docker Hub takes, instead of publishing a cut-off text.

---

## 2026-09-06

The environment translation was rewritten. Values are now passed on as they were
written, and a name that cannot become a property no longer takes the server down
with it.

### Fixed

- **A value is passed on literally.** The properties were assembled in a
generated file that was sourced afterwards, which sent every value through the
shell a second time: `$`, a backtick and `"` in a value were evaluated there. A
password like `pa$(id -u)ss` did not arrive as it was written - the command in it
ran. Values are now built in the shell of `catalina.sh` itself and quoted for the
`eval` it does, so a `$`, a `$(...)`, a quote or a backslash in a value stays
what it is.
- **A name that cannot be a property name no longer stops the start.** An
environment such as `APP_MY NAME` ended up as a second word on the java command
line, and the container died with `Could not find or load main class` naming the
value. Names with anything other than letters, digits and `_` after `APP_` are
now skipped, with a line in the log that says which one.
- **Only a matching pair of quotes is removed.** A leading and a trailing
quotation mark were stripped independently, so `he said "hi" and "bye"` lost its
last character and `"a" and "b"` became `a" and "b`. A pair is only taken off now
when the same quote does not appear inside the value as well.
- **The image is tested before it is published**, not after. The version check
ran after both pushes, so an image that could not start was already on docker hub
by the time anyone saw it.
- **Only the default branch and the weekly schedule publish.** Every push to
every branch built all nine tags, pushed them to docker hub and overwrote the
description there.
- **The line endings are pinned** with a `.gitattributes`. On a checkout that
converts to CRLF, `setenv.sh` reached the image with carriage returns and the
container died with `$'\r': command not found`.

### Added

- **Three tags on JRE 25**: `11.0-jre25`, `10-jre25` and `9-jre25`. `latest` has
been running on JRE 25 for a while - these are the tags for anyone who wants that
JRE together with a name that does not change its Tomcat version underneath.
- **The versions an image really holds are written into it.** A tag names a
Tomcat and a JRE but moves from build to build; `image.tomcat.version`,
`image.java.version` and `org.opencontainers.image.base.digest` say which ones
went in, so two builds of the same tag can be told apart.
- **A local test environment** under `test/`, container-only:
`bash test/test.sh default`. It runs in the pipeline before the build stage, so
a failing test keeps the weekly build from publishing.
- **OCI image labels** (`org.opencontainers.image.*`) next to the label-schema
ones, plus the commit the image was built from.
- A `.dockerignore`, so the build context is the one file the image copies.

### Changed

- **`bin/dockerappenv.sh` is not generated any more.** It was internal and
undocumented; nothing has to be written to the filesystem at startup now, and the
image starts with a read-only root filesystem.
- Upper and lower case are both accepted in a name: `app_database_name` works
like `APP_DATABASE_NAME`. That was always the case, it is documented now.

---

Earlier changes are in the git history of this repository.
