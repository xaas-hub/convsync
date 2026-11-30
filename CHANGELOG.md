# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.3.2](https://github.com/xaas-hub/convsync/compare/v0.3.1...v0.3.2) (2026-11-30)

### Dependencies

* **deps:** bump pikepdf from 10.18.2 to 10.18.3 ([#12](https://github.com/xaas-hub/convsync/issues/12)) ([b50d80e](https://github.com/xaas-hub/convsync/commit/b50d80ebece1617b267cdc3fe102e673473fbe6e))

## [0.3.1](https://github.com/xaas-hub/convsync/compare/v0.3.0...v0.3.1) (2026-11-23)

### Dependencies

* **deps:** bump ocrmypdf from 17.14.1 to 17.14.2 ([#11](https://github.com/xaas-hub/convsync/issues/11)) ([91658c3](https://github.com/xaas-hub/convsync/commit/91658c348eef1090bca2f08219bc95bbbc5b93f1))

## [0.3.0](https://github.com/xaas-hub/convsync/compare/v0.2.2...v0.3.0) (2026-11-16)

### Features

* keep PDF annotations as a Comments section ([4ac86e9](https://github.com/xaas-hub/convsync/commit/4ac86e9b50fe04d5f81103464d1b5413d63b8b63))

### Documentation

* **readme:** document PDF comments and their limits ([6f5c724](https://github.com/xaas-hub/convsync/commit/6f5c724ade3030e76cf8759e9fde19d632783648))

## [0.2.2](https://github.com/xaas-hub/convsync/compare/v0.2.1...v0.2.2) (2026-11-16)

### Documentation

* **readme:** explain how to convert legacy .doc files to .docx ([26f6b22](https://github.com/xaas-hub/convsync/commit/26f6b22c45ca0007a596ec548ba7863a012aa684))

## [0.2.1](https://github.com/xaas-hub/convsync/compare/v0.2.0...v0.2.1) (2026-11-16)

### Dependencies

* **deps:** bump ocrmypdf from 17.13.0 to 17.14.1 ([#10](https://github.com/xaas-hub/convsync/issues/10)) ([9fc7533](https://github.com/xaas-hub/convsync/commit/9fc753314ec0ed2e7b58ea0fdda4d7999aa23a13))

## [0.2.0](https://github.com/xaas-hub/convsync/compare/v0.1.7...v0.2.0) (2026-10-28)

### Features

* convert DOCX and ODT documents ([d73e7dc](https://github.com/xaas-hub/convsync/commit/d73e7dc290634e1b2569df79cfa98dbd0056332a)), closes [#5](https://github.com/xaas-hub/convsync/issues/5)
* convert ODS and XLS spreadsheets ([74de910](https://github.com/xaas-hub/convsync/commit/74de910ae7c90ab78e524db0245f59bd65c22c4e)), closes [#5](https://github.com/xaas-hub/convsync/issues/5)

## [0.1.7](https://github.com/xaas-hub/convsync/compare/v0.1.6...v0.1.7) (2026-10-19)

### Dependencies

* **deps:** bump cycjimmy/semantic-release-action from 6 to 8 ([#8](https://github.com/xaas-hub/convsync/issues/8)) ([a02f4a1](https://github.com/xaas-hub/convsync/commit/a02f4a19d3f69376eddfbb138d1db6fa46af0d35))

## [0.1.6](https://github.com/xaas-hub/convsync/compare/v0.1.5...v0.1.6) (2026-10-14)

### Bug Fixes

* **ocr:** keep the field values of flattened forms with --redo-ocr ([11abfca](https://github.com/xaas-hub/convsync/commit/11abfcab4ef96f6e1748f8948a09e744f99fd4e0))

## [0.1.5](https://github.com/xaas-hub/convsync/compare/v0.1.4...v0.1.5) (2026-10-05)

### Dependencies

* **deps:** bump actions/create-github-app-token from 2 to 3 ([#7](https://github.com/xaas-hub/convsync/issues/7)) ([c8d3dca](https://github.com/xaas-hub/convsync/commit/c8d3dca59da80e74e4d1e3f632a429ebb8d7509a))

### Documentation

* keep LICENSE as the canonical MIT text ([bf44b08](https://github.com/xaas-hub/convsync/commit/bf44b085e5d7b3a2cc1bbe65a5527285eda96d74))
* replace copyleft notice with copyright ([a21c104](https://github.com/xaas-hub/convsync/commit/a21c104e37bfc1b06e8594391f81e5ee69266c7a))

## [0.1.4](https://github.com/xaas-hub/convsync/compare/v0.1.3...v0.1.4) (2026-10-04)

### Documentation

* **readme:** list the supported formats instead of naming them up front ([48b3e3f](https://github.com/xaas-hub/convsync/commit/48b3e3f52f77b14860e59a908f2c3b0d304e0bf6))
* **readme:** mount only _md/ into agent containers ([68fb55b](https://github.com/xaas-hub/convsync/commit/68fb55be39938dc4550a30a4dba3285f79d4f55f))

## [0.1.3](https://github.com/xaas-hub/convsync/compare/v0.1.2...v0.1.3) (2026-10-03)

### Bug Fixes

* **ocr:** add full-page raster check ([e97b487](https://github.com/xaas-hub/convsync/commit/e97b487dd631a3bfcbb188b175082afa35275e29))
* **ocr:** use adaptive Otsu thresholding for text on dark or colored backgrounds ([f773111](https://github.com/xaas-hub/convsync/commit/f773111fa944a5caa197ef7b589c32604f3b0582))

### Documentation

* add AGENTS.md for AI agents ([d8af3a5](https://github.com/xaas-hub/convsync/commit/d8af3a5617665b02172fab02555c4c9a3d1fafa1))

## [0.1.2](https://github.com/xaas-hub/convsync/compare/v0.1.1...v0.1.2) (2026-10-02)

### Dependencies

* **deps:** bump docker/login-action from 3 to 4 ([#4](https://github.com/xaas-hub/convsync/issues/4)) ([b277ce4](https://github.com/xaas-hub/convsync/commit/b277ce4f0ab53fa258a90b67f4c8b341c0510990))
* **deps:** bump hadolint/hadolint-action from 3.4.0 to 3.5.0 ([#2](https://github.com/xaas-hub/convsync/issues/2)) ([34d8f9b](https://github.com/xaas-hub/convsync/commit/34d8f9b52717cc75c972c5540a3027278e954ba0))
* **deps:** bump ocrmypdf from 17.10.0 to 17.13.0 ([#3](https://github.com/xaas-hub/convsync/issues/3)) ([9b9ea25](https://github.com/xaas-hub/convsync/commit/9b9ea2580ab533b3fd7b7de2608d830c20c695f7))

## [0.1.1](https://github.com/xaas-hub/convsync/compare/v0.1.0...v0.1.1) (2026-10-02)

### Dependencies

* **deps:** bump docker/setup-qemu-action from 3 to 4 ([#1](https://github.com/xaas-hub/convsync/issues/1)) ([be55ff1](https://github.com/xaas-hub/convsync/commit/be55ff10814691ff84b1c5738945fc059964400b))

## [0.1.0](https://github.com/xaas-hub/convsync/compare/v0.0.0...v0.1.0) (2026-10-02)

### Features

* initial release ([e51acb9](https://github.com/xaas-hub/convsync/commit/e51acb90c4334f3e34475a22f95a005395c473cb))

### Documentation

* typo ([f9f53fb](https://github.com/xaas-hub/convsync/commit/f9f53fb9b2faefca02200df4c9bba4292bab397f))
