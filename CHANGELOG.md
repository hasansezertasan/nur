# Changelog

## [0.10.1](https://github.com/hasansezertasan/nur/compare/v0.10.0...v0.10.1) (2026-12-22)


### 🧪 Tests

* cover the Python 3.15 dict unpacking comprehension in nox reads ([#340](https://github.com/hasansezertasan/nur/issues/340)) ([825df76](https://github.com/hasansezertasan/nur/commit/825df76282ae0cc7af29120c105ce16025e92544))

## [0.10.0](https://github.com/hasansezertasan/nur/compare/v0.9.0...v0.10.0) (2026-10-15)


### 🚀 Features

* **providers:** add Apache Ant build.xml target discovery ([#309](https://github.com/hasansezertasan/nur/issues/309)) ([ba2849c](https://github.com/hasansezertasan/nur/commit/ba2849c24590ea505fd5420d2c8325102f78824d))


### 🐛 Bug Fixes

* **ci:** ignore short commit shas in typos check ([#321](https://github.com/hasansezertasan/nur/issues/321)) ([5b0773a](https://github.com/hasansezertasan/nur/commit/5b0773a5461d08552c692b1987a39e19cd6c683b))


### 📝 Documentation

* **adr:** accept Gradle and Zed tasks and delegate Procfile to honcho ([#315](https://github.com/hasansezertasan/nur/issues/315)) ([d679265](https://github.com/hasansezertasan/nur/commit/d67926526c7e0c6881be3be42219c1ebf35256f3))
* **providers:** add provider register and supersede ADR 0001 with ADR 0005 ([#311](https://github.com/hasansezertasan/nur/issues/311))G ([88c03c4](https://github.com/hasansezertasan/nur/commit/88c03c43a996e200df7f8e24790c4746e817dc9a))
* **providers:** backfill details from issues 139-150 into the register ([#314](https://github.com/hasansezertasan/nur/issues/314)) ([47d772d](https://github.com/hasansezertasan/nur/commit/47d772d01583a964a68ba44d40f99de9421065f0))
* **providers:** backfill evaluations for the eight pre-register providers ([#312](https://github.com/hasansezertasan/nur/issues/312)) ([2ecf6e5](https://github.com/hasansezertasan/nur/commit/2ecf6e52f6ffa245021f4a2fa3431c255fbbd16b))
* **providers:** preserve issue [#78](https://github.com/hasansezertasan/nur/issues/78) content as register history ([#313](https://github.com/hasansezertasan/nur/issues/313)) ([4e1709d](https://github.com/hasansezertasan/nur/commit/4e1709dca08b35757c49dfac478941bdbf5a26e6))

## [0.9.0](https://github.com/hasansezertasan/nur/compare/v0.8.0...v0.9.0) (2026-10-11)


### 🚀 Features

* **providers:** add Grunt, Gulp, Turborepo, Nx, and workspace discovery ([#304](https://github.com/hasansezertasan/nur/issues/304)) ([c3e8d64](https://github.com/hasansezertasan/nur/commit/c3e8d64b1f6bc2d49d83629962cb694f7488b4eb))

## [0.8.0](https://github.com/hasansezertasan/nur/compare/v0.7.0...v0.8.0) (2026-10-08)


### 🚀 Features

* **make:** adopt tree-sitter for structural target discovery ([#295](https://github.com/hasansezertasan/nur/issues/295)) ([c7c5a1e](https://github.com/hasansezertasan/nur/commit/c7c5a1ecf4644423961101806672c915cba3b27e))

## [0.7.0](https://github.com/hasansezertasan/nur/compare/v0.6.0...v0.7.0) (2026-10-08)


### 🚀 Features

* **rake:** discover Rakefile tasks without executing Ruby ([#283](https://github.com/hasansezertasan/nur/issues/283)) ([dbd6cd6](https://github.com/hasansezertasan/nur/commit/dbd6cd6441b20d98e7158b3cfd2f86107f1e11fa))

## [0.6.0](https://github.com/hasansezertasan/nur/compare/v0.5.0...v0.6.0) (2026-10-08)


### 🚀 Features

* **invoke:** discover tasks.py tasks without executing code ([#277](https://github.com/hasansezertasan/nur/issues/277)) ([cc076c4](https://github.com/hasansezertasan/nur/commit/cc076c4591b1f2c6f6cebf7f9657d4dcd18a7fbe))

## [0.5.0](https://github.com/hasansezertasan/nur/compare/v0.4.0...v0.5.0) (2026-10-02)


### 🚀 Features

* add tox task provider ([#233](https://github.com/hasansezertasan/nur/issues/233)) ([7a8abfd](https://github.com/hasansezertasan/nur/commit/7a8abfdccfef94454b6fc415e67f6e85a3dccd82))
* **providers:** add mask (maskfile.md) command discovery ([#266](https://github.com/hasansezertasan/nur/issues/266)) ([61bdcfe](https://github.com/hasansezertasan/nur/commit/61bdcfe1a0e5002c837ebcab5863438446826b87))
* **providers:** add nox session discovery via AST parsing ([#255](https://github.com/hasansezertasan/nur/issues/255)) ([fa94a85](https://github.com/hasansezertasan/nur/commit/fa94a85cdf38c8b1ce85b63661cc35d41cd2cf8a))
* **providers:** add pre-commit discovery ([#230](https://github.com/hasansezertasan/nur/issues/230)) ([56b36c3](https://github.com/hasansezertasan/nur/commit/56b36c3e065dfb0b7f95299f9964a6e0bb8f94b9))
* **providers:** add VS Code tasks discovery ([#236](https://github.com/hasansezertasan/nur/issues/236)) ([8036eb4](https://github.com/hasansezertasan/nur/commit/8036eb4645a35a274ade391b75b0fd4423a237d2))
* **templates:** add provider issue template for task-discovery formats ([#137](https://github.com/hasansezertasan/nur/issues/137)) ([e02af44](https://github.com/hasansezertasan/nur/commit/e02af44e23a2a19f21eaf417b8a01fa256843380))


### 🐛 Bug Fixes

* **ci:** allow component-gated jobs to skip in the check gate ([#259](https://github.com/hasansezertasan/nur/issues/259)) ([b269a9d](https://github.com/hasansezertasan/nur/commit/b269a9d5825166f9a73538f1c2b2ae8ac9ff0ec8))


### 📝 Documentation

* **adr:** reclassify nox and invoke as AST-discoverable candidates ([#254](https://github.com/hasansezertasan/nur/issues/254)) ([05f5b3a](https://github.com/hasansezertasan/nur/commit/05f5b3a1d807c98e45b071a74ede899ee9eb5fdb))


### 🧪 Tests

* wait for child readiness before sending SIGINT in interrupt tests ([#260](https://github.com/hasansezertasan/nur/issues/260)) ([8b80578](https://github.com/hasansezertasan/nur/commit/8b805789cd8e183f66ddbcb2379797cf8e534318))

## [0.4.0](https://github.com/hasansezertasan/nur/compare/v0.3.0...v0.4.0) (2026-08-13)


### 🚀 Features

* add moon (moonrepo) provider for task discovery ([#121](https://github.com/hasansezertasan/nur/issues/121)) ([9fb4302](https://github.com/hasansezertasan/nur/commit/9fb4302969e3c2f0d4124ad537bcf51e719f2437))


### ♻️ Refactoring

* **just:** parse justfile statically instead of shelling out ([#122](https://github.com/hasansezertasan/nur/issues/122)) ([0362df9](https://github.com/hasansezertasan/nur/commit/0362df9ff0e4f100d0e537c0da6fc50d5c46a531))

## [0.3.0](https://github.com/hasansezertasan/nur/compare/v0.2.1...v0.3.0) (2026-08-12)


### 🚀 Features

* add cargo-make provider for task discovery ([#92](https://github.com/hasansezertasan/nur/issues/92)) ([6ccd6b1](https://github.com/hasansezertasan/nur/commit/6ccd6b12884055cf8e0698907eaef2e40d397dbe))
* add composer provider for task discovery ([#109](https://github.com/hasansezertasan/nur/issues/109)) ([c0882b4](https://github.com/hasansezertasan/nur/commit/c0882b49dcd29c520151b623931677e41aeae02c))
* add deno provider for task discovery ([#93](https://github.com/hasansezertasan/nur/issues/93)) ([ee096f7](https://github.com/hasansezertasan/nur/commit/ee096f76066a2c72e5a1428ae4c0d8e48f2fd283))


### 🐛 Bug Fixes

* **renovate:** resolve copier template git-tags lookup failure ([#85](https://github.com/hasansezertasan/nur/issues/85)) ([b4eb59f](https://github.com/hasansezertasan/nur/commit/b4eb59f758cf93f6a27aa7bb020613ad80bd325d))


### ♻️ Refactoring

* adopt the template's src/nur/core/ package layout ([#107](https://github.com/hasansezertasan/nur/issues/107)) ([3ff5afa](https://github.com/hasansezertasan/nur/commit/3ff5afa29f27c9096c5afe8e17a021d3b869418f))


### 📝 Documentation

* add ADR-0001 provider selection criteria ([#90](https://github.com/hasansezertasan/nur/issues/90)) ([0c76d8f](https://github.com/hasansezertasan/nur/commit/0c76d8f3a0a1ceb7a948d3d0f7de31f8f5ef9f0b))

## [0.2.1](https://github.com/hasansezertasan/nur/compare/v0.2.0...v0.2.1) (2026-08-06)


### 🐛 Bug Fixes

* correct stale `nur-tui` references and pre-PyPI install docs ([#59](https://github.com/hasansezertasan/nur/issues/59)) ([0381e10](https://github.com/hasansezertasan/nur/commit/0381e10763084c07a988940606117bff3061b43b))
* migrate suppression comments to ruff 0.16 structured syntax ([#66](https://github.com/hasansezertasan/nur/issues/66)) ([0b7469d](https://github.com/hasansezertasan/nur/commit/0b7469d6915e34b152e11191b724ef2df26c7b18))


### 🛠 Build

* **deps:** include all dependency groups in dev ([#60](https://github.com/hasansezertasan/nur/issues/60)) ([dd9f91b](https://github.com/hasansezertasan/nur/commit/dd9f91ba42776d11558d181b0f00113549259382))

## [0.2.0](https://github.com/hasansezertasan/nur/compare/v0.1.0...v0.2.0) (2026-08-05)


### 🚀 Features

* **providers:** add mise provider for task discovery ([#33](https://github.com/hasansezertasan/nur/issues/33)) ([adc7b66](https://github.com/hasansezertasan/nur/commit/adc7b66be6bb4d7efe9a1a222c83102ea145adf7))
* **providers:** add xc provider for task discovery ([#37](https://github.com/hasansezertasan/nur/issues/37)) ([e701f97](https://github.com/hasansezertasan/nur/commit/e701f97d4b9cbc43d5095f38f1761a44409c31b8))
* start the TUI instantly and run task discovery in the background ([#17](https://github.com/hasansezertasan/nur/issues/17)) ([484bf60](https://github.com/hasansezertasan/nur/commit/484bf60ea25aae8a3a73fd1a3eb0fae41a1fb37e))
* support `python -m nur` as a console-script alias ([#9](https://github.com/hasansezertasan/nur/issues/9)) ([2809f43](https://github.com/hasansezertasan/nur/commit/2809f435ea64abcc9978e08f535e6a3b55436abb))

## 0.1.0 (2026-07-31)


### 🚀 Features

* scaffold nur from copier-pyproject with Typer CLI and Textual TUI ([6046e58](https://github.com/hasansezertasan/nur/commit/6046e58a1a0c2b222d8a479977c87e526229193c))


### 🐛 Bug Fixes

* exclude release-please CHANGELOG.md from markdownlint ([#5](https://github.com/hasansezertasan/nur/issues/5)) ([5d92138](https://github.com/hasansezertasan/nur/commit/5d92138b9215f9ce21e71bcc442f95dfcb3b87c9))
* repair CI and release-please failures from initial scaffold ([#3](https://github.com/hasansezertasan/nur/issues/3)) ([a37b189](https://github.com/hasansezertasan/nur/commit/a37b189112438ed33ada574cd72835dd9dc6753f))


### 🧪 Tests

* **tui:** harden flaky interrupt test with wall-clock wait ([#6](https://github.com/hasansezertasan/nur/issues/6)) ([c8fc893](https://github.com/hasansezertasan/nur/commit/c8fc893cbb548fe1b034997ed9f406677c0495c3))
