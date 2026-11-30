# arrange

Arrange is a companion to [fx](go.uber.org/fx) that adds some standard, opinionated APIs for common dependency injection tasks.  Refer to the godoc for more information and examples.

[![Build Status](https://github.com/rdkcentral/arrange/actions/workflows/ci.yml/badge.svg)](https://github.com/rdkcentral/arrange/actions/workflows/ci.yml)
[![Go Report Card](https://goreportcard.com/badge/github.com/rdkcentral/arrange)](https://goreportcard.com/report/github.com/rdkcentral/arrange)
[![Apache V2 License](http://img.shields.io/badge/license-Apache%20V2-blue.svg)](https://github.com/rdkcentral/arrange/blob/main/LICENSE)
[![GitHub Release](https://img.shields.io/github/release/rdkcentral/arrange.svg)](https://github.com/rdkcentral/arrange/releases)
[![GoDoc](https://pkg.go.dev/badge/github.com/rdkcentral/arrange)](https://pkg.go.dev/github.com/rdkcentral/arrange)

> [!NOTE]
> This repository moved from [xmidt-org/arrange](https://github.com/xmidt-org/arrange).
> The Go module path is now `github.com/rdkcentral/arrange`. To migrate, change
> imports of `github.com/xmidt-org/arrange` to `github.com/rdkcentral/arrange`.

## Summary

Arrange provides some additional utility for microservices built on [fx](go.uber.org/fx).  In particular, `arrangehttp` provides a lightly opinionated way to bootstrap clients and servers.


## Table of Contents

- [Code of Conduct](#code-of-conduct)
- [Details](#details)
- [Install](#install)
- [Contributing](#contributing)

## Code of Conduct

This project and everyone participating in it are governed by the [XMiDT Code Of Conduct](https://xmidt.io/code_of_conduct/).
By participating, you agree to this Code.

## Install

go get github.com/rdkcentral/arrange

## Contributing

Refer to [CONTRIBUTING.md](CONTRIBUTING.md).
