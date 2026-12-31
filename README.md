# @bitsentry/connector-wazuh

BitSentry code connector for Wazuh alerts and index queries.

## Install

In BitSentry Desktop, open **Installed connectors** in the settings and press
**Install connector**. You can also use the command line:

```sh
bitsentry connector install wazuh
```

Both download `wazuh.connector.js` from the
[releases of this repository](https://github.com/bitsentry-ai/bitsentry-connector-wazuh/releases)
and check it against the checksum in the BitSentry connector index.

## Local development

```sh
pnpm install --ignore-workspace
pnpm run format
pnpm run lint
pnpm run typecheck
pnpm test
pnpm run build
```

## Pagination

Alert pagination cursors are versioned opaque values that include the sort
order. A cursor must be replayed with the same `sortOrder` that created it.
Cursors from the legacy raw-array format are deliberately rejected; restart
the query without a cursor to receive a versioned cursor.

## License

Apache-2.0
