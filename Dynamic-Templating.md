# Toolchain DYML

The format of the toolchain template file is described in detail in this document.

## Toolchain format

```yml
version: '2'
messages:
  $i18n:

template:
  name: 
  description:
  header:
  icon:
  required:
  info:

toolchain:
  name:
  description:
  generator:
  template:
  key:

services:
  name:
  service:

form:
  service_id:
    schema:
      $ref:
    parameters:

```
# Toolchain format, section by section

Use the following reference material to understand the content of each section of the toolchain file. You can find examples and learn what is required or optional. 