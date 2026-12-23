# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Fixed

- Clear auto-filled subject after mail is sent or the mailbox is closed

## [1.0.2] - 2026-12-23

### Changed

- bump version to 1.0.2
- sync agent skills and rules
- rewrite README in plain language and align with code

## [1.0.1] - 2026-12-05

### Changed

- Update CHANGELOG.md
- Fix subject refresh and read typed money (#1)

### Fixed

- clear auto-filled subject after mail is sent or closed (#2)

## [1.0.0] - 2026-11-19

### Changed

- Bump version to 1.0.0
- Read typed money from the mail money input
- Hook SendMailFrame_Update and add /subject debug
- Add Subject addon: fill mail subject from first item or money amount
