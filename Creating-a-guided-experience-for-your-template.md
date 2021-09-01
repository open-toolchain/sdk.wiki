This document outlines how to create a guided setup experience for your toolchain template. The guided experience takes users through the toolchain setup process with a series of steps that are presented in a logical order. A navigator on the left side of the page indicates where they are in the setup process and also provides navigation. The configuration options for the current step are displayed in the main area of the page.

![](https://github.com/open-toolchain/sdk/blob/master/images/guided_experience.png)

## Toolchain.yml

To begin you must increase the version to 3 and add a **wizard** object as a child of **template**. 

![](https://github.com/open-toolchain/sdk/blob/master/images/guided_toolchain.png)

The wizard object defines the structure of the guided experience. It can be defined inline however it is recommended to use a separate file as this definition can become quite large. The example above uses **wizard.yml** to hold the definition.

## Wizard.yml

