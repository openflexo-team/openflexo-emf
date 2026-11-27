# openflexo-emf — EMF technology adapter

**Status:** Active <!-- Active · Frozen · POC · Deprecated · Retired: same as TA-CATALOG.md -->

Connects FML to EMF models and their Ecore metamodels (UML included): the classes of a metamodel become FML types, the objects of a model are played by roles.

| | |
|---|---|
| Technology | Eclipse Modeling Framework (Ecore, XMI) and UML2 |
| Libraries | `org.eclipse.emf.ecore.xmi` 2.41.0, `org.eclipse.emf.ecore` 2.43.0, `profile-standard` 1.0.0, `common` 2.0.1, `types` 2.0.0, `uml-resources` 5.0.1, `uml` 5.0.1 |
| Family | `DOC` · `R/W` (see the classification of `openflexo-technology-adapters/TA-CATALOG.md`) |
| Resource factories | `EMFMetaModelResourceFactory` (.ecore, .jar), `EMFModelResourceFactory` |
| Test resource center | `http://openflexo.org/emf-test` |

## FML surface

| Model slot | FML name | Roles | Edition actions and behaviours | Fetch requests |
|---|---|---|---|---|
| `EMFModelSlot` | `EMFModelSlot` | `EMFObjectRole`, `EMFClassRole`, `EMFEnumRole` | `CreateEMFModel`, `DuplicateEMFModel`, `AddEMFObject` | `SelectEMFObject`, `SelectUniqueEMFObject` |

## Example

From the test resource center (`FMLExamples/SimpleBPMNProcess.fml`):

```fml
use org.openflexo.technologyadapter.emf.EMFModelSlot as EMF;

@URI("http://www.openflexo.org/test/emf/SimpleBPMNProcess.fml")
public model SimpleBPMNProcess {

}
```

## Modules

| Module | Content |
|---|---|
| `emf-ta` | adapter, model slots, resources, domain model, dictionaries |
| `emf-ta-ui` | controller, icons, module views, inspectors |
| `emf-ta-test` | tests |
| `emf-ta-test-rc` | test resource center |
| `emf-ta-rc` | resource center shipped with the adapter |

## Build and test

From `openflexo-dev` (local sources of the whole platform):

    ./gradlew --continue :openflexo-emf:emf-ta-test:cleanTest :openflexo-emf:emf-ta-test:test

Tests run with `ignoreFailures = true`: read the `Results:` line, not the exit status.

## Known defects and backlog

- Known defects: [KNOWN_DEFECTS.md](KNOWN_DEFECTS.md) (`EMF-D-<n>`), fixed ones in `FIXED_DEFECTS.md` (created with the first fixed defect).
- Features, evolutions and user requests: [BACKLOG.md](BACKLOG.md) (`EMF-F-<n>`).
- Issues: https://github.com/openflexo-team/openflexo-emf/issues

## License

Dual-licensed under the EUPL (1.1 or later) and the GNU GPL (3 or later), as stated in the header of each source file;
[LICENSE](LICENSE) holds the text of the GPL.
