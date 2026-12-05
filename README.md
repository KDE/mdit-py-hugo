<!--
SPDX-FileCopyrightText: 2023 Phu Hung Nguyen <phuhnguyen@outlook.com>
SPDX-License-Identifier: CC-BY-SA-4.0
-->

# mdit-py-hugo

Collection of markdown-it-py plugins and extensions that add supports for Hugo syntaxes and functionalities.

Currently compliant with Hugo 0.110.0.

## Available plugins

| Plugin             | Type   | Description |
| ------------------ | ------ |------------ |
| `attribute_plugin` | parser | Rules to parse [Hugo specific attributes](https://gohugo.io/content-management/markdown-attributes/). |
| `shortcode_plugin` | parser | Rules to parse [Hugo Shortcodes](https://gohugo.io/content-management/shortcodes)|

The plugins can be used with markdown-it-py as described in the upsteam documentation: https://markdown-it-py.readthedocs.io/en/latest/using.html#plugins-load

## Install

```bash
pip install mdit-py-hugo
```

## Development

- With Conda

```bash
conda env create -f environment.yml
conda activate mph
poetry install --no-root
```
