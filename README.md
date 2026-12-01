# krakend-lua

Runs Lua scripts that modify requests and responses at the endpoint, proxy and backend levels.

- **Powers:** [Lua scripts](https://www.krakend.io/docs/endpoints/lua/) in KrakenD Community Edition and Enterprise
- **Config namespaces:** `modifier/lua-endpoint`, `modifier/lua-proxy`, `modifier/lua-backend`
- **Go module:** `github.com/krakend/krakend-lua/v3`

> [!NOTE]
> **Using KrakenD?** You don't need this repository. The component is already built into the KrakenD binary: configure it as the [documentation](https://www.krakend.io/docs/endpoints/lua/) explains.

## For Go developers

This is a component for the [Lura Project](https://luraproject.org/), the open source framework KrakenD is built on. To use it in your own Lura-based gateway:

```bash
go get github.com/krakend/krakend-lua/v3
```

## Contributing

Bug reports and pull requests are welcome in this repository. For questions about using KrakenD, see the [documentation](https://www.krakend.io/docs/) or open an issue in [KrakenD CE](https://github.com/krakend/krakend-ce/issues).

## License

Apache 2.0. See [LICENSE](LICENSE).
