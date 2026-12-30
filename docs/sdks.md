# Language support

| Language | State |
| --- | --- |
| Rust | Use the `openari-core` crate from the repository. The API may still change. |
| C | Experimental interface, ABI version 1 |
| Python, Go, .NET, Java | Planned |

No packages are published yet. Other languages can call the C interface or run
the [`openari` command](cli.md) and read its JSON report.

All bindings will share the same native engine, policies, and test files, so
they give the same results. See the
[binding plan](https://github.com/open-ari/open-ari-core/blob/main/bindings/README.md).
