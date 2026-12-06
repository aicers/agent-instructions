<!-- BEGIN shared:node -->
## Package manager

- This project uses **pnpm** exclusively. NEVER use `npm`, `bun`, `yarn`,
  or any other package manager.
- Run CLI tools through `pnpm`. For linting, formatting and type checking,
  prefer the `package.json` scripts over hand-written equivalents: a script
  runs the tool with the options and configuration CI uses. NEVER use `npx`:
  where the name is not already installed it resolves and installs a remote
  package instead of failing, so a typo or a dependency someone dropped
  becomes a silent download. Run a project dependency with
  `pnpm exec <tool>`. Run a one-off that is deliberately not a dependency —
  a scaffolder, a utility a scheduled job reaches for — with
  `pnpm dlx <tool>@<version>`, naming an exact version and never a dist-tag:
  `@latest` pins nothing, so a scheduled run executes whatever was published
  since the last one.
- Install with the lockfile as the authority — CI runs
  `pnpm install --frozen-lockfile`, so a `package.json` change that never
  reached `pnpm-lock.yaml` fails there instead of resolving to something
  nobody chose.
- Do not add a dependency for something an existing dependency already
  provides, and do not add one without a stated reason.

## TypeScript

- Do not use `any`. Data crossing a boundary — a network response, a
  file, an environment variable, a third-party callback — enters as
  `unknown` and is validated or narrowed at that boundary, before
  anything downstream sees it.
- Do not suppress a TypeScript or Biome diagnostic — `@ts-expect-error`,
  `biome-ignore` — without a comment saying why the suppression is
  correct. Never `@ts-ignore`: it outlives the error it was written for
  and goes on hiding whatever appears on that line next, where
  `@ts-expect-error` fails once the error it names is gone.
- A suppression is not a substitute for a type. Where a rule here already
  names what to write instead — `unknown` and a narrowing, a discriminated
  union, the type a dependency already exports — write that. Suppressing
  the rule that forbids `any` still leaves an `any`, and a comment
  recording that the real type was inconvenient is not a reason. What
  makes one is a shape nobody here controls, or a test whose point is
  that the code under it does not type-check:

  ```ts
  // biome-ignore lint/suspicious/noExplicitAny: the vendor declares this
  // callback `any`; every value out of it is narrowed before use
  ```

- Never write a double assertion (`as unknown as T`). A single `as` still
  has to be plausible to the compiler; routing through `unknown` removes
  even that, so what is left asserts a relationship nothing checked. This
  binds the code you write — generated output belongs to whatever emits
  it, and editing it by hand is undone on the next run.
- Do not use non-null assertions (`!`) to satisfy the compiler. Narrow the
  value, or handle the absent case.
- Prefer discriminated unions over optional fields when a finite set of
  shapes is expected.
- Never interpolate a secret into a log line, an error message, or a
  serialized response.

## TLS key exchange

Where the code opens or accepts TLS connections:

- Connections between our own components use TLS 1.3 and only the hybrid
  key-exchange group X25519MLKEM768. Do not use pure ML-KEM. This set —
  TLS 1.3, X25519MLKEM768 as the only group offered or accepted, and the
  library's TLS 1.3 cipher suites — is the default profile.
- Servers accept only X25519MLKEM768. Clients connecting to our own
  components offer only X25519MLKEM768. A client connecting to an
  external service follows the external-connection rules below.
- A server, a client connecting to our own components, or an external
  client on the default profile must explicitly set its groups: the
  library's default list includes classical groups.
- Set the key-exchange groups, TLS version and cipher suites in one
  place, named in the repository's own `TLS key exchange settings`
  section. An external client on the default profile takes them from
  that same place; there is no second definition. Outside that place,
  code must not name a key-exchange group; tests are the exception.
- Tests for a server, a client connecting to our own components, or an
  external client on the default profile check the negotiated group and
  check that a peer offering only X25519 is rejected. An external client
  on library defaults is tested to still negotiate with a peer that
  accepts only X25519. A customer-configured connection is tested with
  `allow_classical_key_exchange` off, where it fails against a peer that
  accepts only X25519 and the failure names the setting, and on, where
  it succeeds. The failure causes below are tested where the client
  reports them, including an SMTP server on a port other than 465 that
  does not offer STARTTLS: nothing is sent, and the failure is cause 4.
  These tests use local test servers only, never a live external host.
- Split a configuration used for both our own components and an external
  service into two configurations: internal and external. External
  connections whose profiles differ and that share one client
  configuration choose the profile per request, or split the
  configuration.
- Classify configurations by the roots they trust. A configuration that
  trusts our CA bundle or an anchor we received is internal. One that
  trusts only public roots (the library's bundled public roots or the OS
  trust store) is external. One that trusts both our CA bundle or a
  received anchor and public roots is internal: like every internal
  client, it uses TLS 1.3 and offers only X25519MLKEM768. A CA that an
  operator supplies for a customer-configured endpoint is not an anchor
  we received: a configuration that trusts it is external.
- An internal client whose key-exchange groups cannot be set stays as it
  is when its server accepts only X25519MLKEM768: the handshake can then
  only negotiate that group. An external client whose key-exchange
  groups cannot be set stays as it is too. List either client and the
  reason under the remaining exceptions in the repository's own
  `TLS key exchange settings` section.
- If that section does not exist yet, the first pull request that needs
  it to name the one place, list an external client or list an exception
  adds it.

For a client toward a service outside our own components:

- A fixed peer is a connection to a host written in the code. If every
  host the connection reaches, redirects followed, accepts a hybrid-only
  handshake, the connection uses the default profile only, with no
  classical fallback. A host accepts a hybrid-only handshake when a
  TLS 1.3 handshake in which the client offers only X25519MLKEM768
  completes, with the certificate and the host name verified.
- If any one of those hosts refuses, that connection alone uses the
  library defaults: hybrid offered first, classical fallback, the
  library's TLS versions. The repository's own section records the
  refused host and the date it was checked. The verdict is made per
  connection, such as one feed or one source, not per client object or
  per service: two hosts of one provider can differ. A library-default
  connection that negotiates a classical group has not failed and shows
  nothing to the user; the repository's section is where it is known.
- A fixed connection on the default profile whose peer later starts
  refusing fails, and the failure is shown as the failure rule below
  says. The fallback does not come back by itself, and fixed peers get
  no operator switch. Restoring the fallback, or moving a
  library-default connection to the default profile once all its hosts
  accept, is a pull request that also changes the verdict in the
  repository's section.
- A customer-configured endpoint, one whose address an operator
  chooses, uses the default profile by default, even when its peer
  accepts hybrid today: the customer chooses and changes the peer, and a
  TLS-inspection device or relay in between can refuse. An operator may
  allow classical key exchange per connection; that connection alone
  then uses the library defaults, still offering hybrid first. Off is
  the default. The name is the same everywhere: the setting
  `allow_classical_key_exchange`, the environment variable
  `<PREFIX>_ALLOW_CLASSICAL_KEY_EXCHANGE`, the command-line flag
  `--<prefix>-allow-classical-key-exchange`, and the label
  "Allow classical key exchange" on a settings screen. The setting sits
  beside the connection's other settings and is set and changed the same
  way as they are; a connection with it on shows it wherever its
  settings are shown. Code keeps no list of providers known to accept
  hybrid.
- SMTP to a customer's mail server requires STARTTLS on every port
  other than 465, which uses implicit TLS. If the server does not offer
  STARTTLS or refuses the command, the mail is not sent and the failure
  is cause 4 below. There is no option to send without TLS. The
  upgraded session follows the customer-configured rule above; a
  handshake that fails after the upgrade is cause 1 or 2.
- Connection and TLS failures of every external connection,
  library-default ones included, reach the place where the feature shows
  its result or status, not only a log line. An action a user starts,
  such as a connection test, a fetch-now button, an invitation mail, an
  analysis request or a CLI command, carries the failure in its response
  or output. A periodic job, such as a feed refresh, an export or a
  download, keeps the time of its last failure, the peer host and the
  cause on that feature's status until the next success. Only where
  a feature has no result or status a user sees is the log line that
  place; the line then names the cause, and the repository's section
  names that connection. HTTP status errors and errors in response
  content stay as they are shown today. Tell four causes apart:
  - Cause 1: the TCP connection succeeded but the TLS handshake did not
    complete, and not because of the certificate: a `handshake_failure`
    or `protocol_version` alert, no common group, or the connection
    closed or reset during the handshake, which is how some servers
    refuse. The message reads "TLS handshake failed: the peer may not
    accept TLS 1.3 and the post-quantum key exchange X25519MLKEM768";
    for a customer-configured connection it also names that
    connection's `allow_classical_key_exchange` setting.
  - Cause 2: certificate verification failed.
  - Cause 3: the TCP connection failed: it was refused, name resolution
    failed, or it timed out.
  - Cause 4, SMTP only: the server did not offer STARTTLS or refused the
    command. The message says the server does not support STARTTLS, so
    the mail was not sent, and advises enabling STARTTLS on the server
    or using port 465.
- Where a library hides the error code, for example by wrapping a TLS
  error in a generic socket error, read the cause from the remaining
  message and from the original error it wraps. A failure that cannot
  be classified is recorded as cause 1.
- Never retry with weaker settings: another profile, another TLS
  version or plaintext. An existing retry with the same settings stays
  only for causes 2 and 3 and for an unclassifiable failure recorded as
  cause 1; an identified cause 1 and cause 4 fail at once.
- The repository's own `TLS key exchange settings` section lists every
  external client with its peer or peers; its profile, which is the
  default profile, library defaults, or customer-configured together
  with where `allow_classical_key_exchange` is set; the evidence for
  that profile, which for a fixed peer on the default profile is the
  hosts checked and the date, and for library defaults the refused host
  and the date; and where its failure shows. A pull request that adds
  an external client adds it there in the same pull request, after
  checking a fixed peer's hosts with a hybrid-only handshake.
<!-- END shared:node -->
