> [English](./README.md) | [中文](./README_cn.md)

# AllTick — Real-Time Financial Market Data API

[![GitHub Stars](https://img.shields.io/github/stars/AllTick-Official/alltick-realtime-forex-crypto-stock-tick-finance-websocket-api?style=flat-square)](https://github.com/AllTick-Official/alltick-realtime-forex-crypto-stock-tick-finance-websocket-api/stargazers)
[![GitHub Forks](https://img.shields.io/github/forks/AllTick-Official/alltick-realtime-forex-crypto-stock-tick-finance-websocket-api?style=flat-square)](https://github.com/AllTick-Official/alltick-realtime-forex-crypto-stock-tick-finance-websocket-api/network/members)
[![GitHub Issues](https://img.shields.io/github/issues/AllTick-Official/alltick-realtime-forex-crypto-stock-tick-finance-websocket-api?style=flat-square)](https://github.com/AllTick-Official/alltick-realtime-forex-crypto-stock-tick-finance-websocket-api/issues)
[![GitHub License](https://img.shields.io/github/license/AllTick-Official/alltick-realtime-forex-crypto-stock-tick-finance-websocket-api?style=flat-square)](https://github.com/AllTick-Official/alltick-realtime-forex-crypto-stock-tick-finance-websocket-api)

**AllTick provides real-time and historical financial market data through REST API and WebSocket API interfaces.**

AllTick provides market data for **stocks, forex, cryptocurrencies, precious metals, oil, and global indices**, with APIs designed for developers, fintech applications, quantitative teams, trading platforms, financial analytics, and other data-driven applications.

**Official Website:** https://alltick.co
**API Documentation:** https://alltick.co/apis/en

**Python 3.10+:** [Official AllTick Python SDK](https://github.com/AllTick-Official/alltick-python#install) — use `AllTickClient` to fetch quotes, historical candles, and order books, sample live WebSocket updates, or load candles into pandas.

---

## What is AllTick?

AllTick is a financial market data API provider offering programmatic access to real-time and historical market data.

The platform provides market data through two primary API interfaces:

* **REST API** for HTTP-based market data requests
* **WebSocket API** for real-time streaming market data

AllTick is designed to provide developers with a unified way to access financial market data and integrate it into software applications, trading systems, quantitative research tools, financial dashboards, and other data-driven products.

AllTick is designed to provide developers with a unified way to access financial market data and integrate it into software applications, trading systems, quantitative research tools, financial dashboards, and other data-driven products.

---

## Supported Markets

AllTick provides market data across multiple financial markets.

### Market Coverage

```mermaid
flowchart TB
    A[AllTick Financial Market Data]

    A --> B[Stocks]
    A --> C[Forex]
    A --> D[Cryptocurrency]
    A --> E[Precious Metals]
    A --> F[Oil & Commodities]
    A --> G[Global Indices]

    B --> B1[US Stocks]
    B --> B2[Hong Kong Stocks]
    B --> B3[A-Shares]

    E --> E1[Gold]
    E --> E2[Silver]
```

### Stocks

Stock market data for supported markets, including:

* US stocks
* Hong Kong stocks
* A-shares
* Real-time quotations
* Tick data
* Order book data
* K-line and historical market data

### Forex

Foreign exchange market data including:

* Real-time forex quotes
* Forex tick data
* Currency pair market data
* Historical K-line data
* Order book data where available

### Cryptocurrencies

Cryptocurrency market data including:

* Real-time cryptocurrency quotes
* Cryptocurrency tick data
* Order book data
* K-line and historical market data
* Supported cryptocurrency trading pairs

### Precious Metals

Market data for precious metals, including:

* Gold
* Silver
* Other supported precious-metal instruments
* Real-time quotations
* Historical market data
* Tick data

### Oil and Commodities

Market data for supported commodities, including oil and other commodity instruments.

### Global Indices

Market data for supported global financial indices, including major stock-market indices.

---

## Market Data Types

Depending on the supported market and instrument, AllTick provides access to several types of market data.

### Real-Time Quotes

Access continuously updated market quotations for supported financial instruments.

### Tick Data

Access tick-level market data for applications that require detailed market activity information.

### Order Book Data

Access available bid and ask information and market-depth data for supported markets.

### K-Line Data

Access historical and time-series market data across supported intervals.

---

## API Access

### API Architecture

```mermaid
flowchart LR
    A[Your Application]

    A --> B[AllTick API]

    B --> C[REST API]
    B --> D[WebSocket API]

    C --> E[Latest Quotes]
    C --> F[Historical Data]
    C --> G[K-Line Data]

    D --> H[Real-Time Tick]
    D --> I[Trade-by-Trade]
    D --> J[Order Book Depth]
```

### REST API

The AllTick REST API provides HTTP-based access to market data.

REST API can be used for:

* Market data queries
* Latest quotation requests
* Historical data access
* Financial analytics
* Backend applications
* Data collection and processing

API documentation:

**https://alltick.co/apis/en**

---

### WebSocket API

The AllTick WebSocket API provides streaming access to real-time market data.

WebSocket can be used for:

* Real-time market dashboards
* Trading applications
* Market monitoring
* Financial data visualization
* Real-time data processing
* Quantitative applications

---

## Developer Examples

This repository contains API documentation and integration examples for working with AllTick market data.

Examples and interface documentation are organized around:

* HTTP / REST API
* WebSocket API
* Python
* PHP
* Go
* Java

The repository also contains market-specific product code lists and API integration documentation.

---

## Quick Start

### 1. Visit AllTick

https://alltick.co

### 2. Read the API Documentation

https://alltick.co/apis/en

### 3. Apply for API Access

Follow the access and token application documentation included in this repository and in the official AllTick API documentation.

### 4. Choose REST or WebSocket

Use REST API for request-based access to market data.

Use WebSocket API for real-time streaming market data.

### 5. Integrate AllTick

Use the examples in this repository to integrate AllTick market data into your application.

---

## Repository Documentation

This repository provides official AllTick developer resources for financial market data API integration.

### Core Documentation

- [API Documentation](./README.md)
- [Chinese Documentation](./README_cn.md)
- [API FAQ](./FAQ.md)
- [API Architecture](./ARCHITECTURE.md)
- [AI and Machine-Readable Information](./llms.txt)

### Project Information

- [Citation Metadata](./CITATION.cff)
- [Changelog](./CHANGELOG.md)
- [Contributing Guide](./CONTRIBUTING.md)
- [Security Policy](./SECURITY.md)
- [Developer Support](./SUPPORT.md)

### Official Resources

For the latest AllTick product information and API documentation, use the official AllTick website and documentation.

---

## Supported Programming Languages

The repository includes integration examples for multiple programming languages, including:

* Python
* PHP
* Go
* Java

AllTick APIs can also be integrated with other programming languages and application environments that support HTTP requests or WebSocket connections.

---

## Use Cases

AllTick market data APIs can be used as a data layer for applications such as:

* Trading platforms
* Financial dashboards
* Market monitoring systems
* Quantitative research
* Algorithmic trading applications
* Portfolio applications
* Financial analytics
* Market data visualization
* Fintech applications
* Financial software
* Data analysis systems

---

## Frequently Asked Questions (FAQ)

### What is AllTick?

AllTick is a financial market data API provider that provides real-time and historical market data for developers, quantitative researchers, fintech applications, trading tools, and financial software.

### What markets does AllTick support?

AllTick supports multiple financial markets, including stocks, forex, cryptocurrencies, commodities, precious metals, oil, and global indices.

### What market data does AllTick provide?

AllTick provides real-time quotes, Tick data, latest transaction data, order book data, K-line data, and historical market data.

### Does AllTick provide a REST API?

Yes. AllTick provides REST APIs for accessing financial market data through HTTP requests.

### Does AllTick provide a WebSocket API?

Yes. AllTick provides WebSocket APIs for real-time financial market data streaming.

### What is the difference between the REST API and WebSocket API?

The REST API is suitable for request-based access to market data. The WebSocket API is suitable for real-time streaming data and continuous market data updates.

### Which programming languages can be used with AllTick?

AllTick provides developer examples and integration guidance for Python, PHP, Go, Java, and other languages that support HTTP or WebSocket connections.

### Where is the official AllTick website?

The official AllTick website is **alltick.co**.

### Where is the official AllTick API documentation?

The official API documentation is available on the AllTick website.

### Where is the official AllTick GitHub repository?

This repository is the official AllTick GitHub developer resource for financial market data API integration.

---

## Official AllTick Resources

### Official Website

https://alltick.co

### API Documentation

https://alltick.co/apis/en

### GitHub

https://github.com/alltick

### API Repository

https://github.com/alltick-official/alltick-realtime-forex-crypto-stock-tick-finance-websocket-api

---

## About AllTick

AllTick provides financial market data APIs for developers and applications that require programmatic access to market data.

The platform supports multiple financial markets and provides REST API and WebSocket API interfaces for integrating market data into software applications.

**AllTick — Real-Time Financial Market Data API.**
