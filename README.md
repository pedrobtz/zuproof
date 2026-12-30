# zuproof

zuproof has moved into [zutable](https://github.com/pedrobtz/zutable).
This repository is archived and is no longer developed.

zutable now holds zuproof's translator, claims, checks and Lean library.
They ship in zutable 0.2.0, and r-universe builds them from zutable's
`main` until then. The functions are renamed:

| zuproof | zutable |
| --- | --- |
| `claim()` | `proof_claim()` |
| `assume()` | `proof_assume()` |
| `check()` | `proof_check()` |
| `same()` | `proof_same()` |
| `same_total()` | `proof_same_total()` |
| `lean_source()` | `lean_source()` |
| `lean_as()` | `lean_as()` |
| `install_elan()` | `install_elan()` |
| `uninstall_elan()` | `uninstall_elan()` |

Install zutable instead:

``` r
install.packages("zutable", repos = "https://pedrobtz.r-universe.dev")
```

Issues are filed in [zutable](https://github.com/pedrobtz/zutable/issues).
zuproof's open issues moved there with the label `from:zuproof`. The
history of this repository is kept in zutable's, under its new paths.

zuproof 0.1.0 still works. The `ZuProof` commit its `check()` pins is
served from this archived repository.
