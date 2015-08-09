C++ Guides: **GAMS Primer** | [[Creating Algorithms|Creating-Algorithms-(C)]] | [[Creating Platforms|Creating-Platforms-(C)]]  

***
# Introduction

GAMS provides many debugging features. The most powerful of these is a configurable logging system based on the [MADARA Logger](http://madara.sourceforge.net/docs/cpp/d1/d24/classMadara_1_1Logger_1_1Logger.html). Additionally, GAMS exposes a [Knowledge_Base](http://madara.sourceforge.net/docs/cpp/df/d02/classMadara_1_1Knowledge__Engine_1_1Knowledge__Base.html) and special status variables and containers that track interactions between algorithms and platforms.

***
# Logging

Logging is the practice of printing messages to an output sink, usually to help with tracing execution of software. GAMS supports logging internal messages to any combination of terminal windows, system loggers, and files.

***
## Logging Targets

Targets for GAMS logging are set in the same way that they are set for any [MADARA Logger](http://madara.sourceforge.net/docs/cpp/d1/d24/classMadara_1_1Logger_1_1Logger.html).

All MADARA loggers start with an output target of stderr.

***
## Logging Levels

