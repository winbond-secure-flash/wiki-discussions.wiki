# Safeguarding Boot Code and Other Critical Data

**Source:** [Winbond Technical Articles](https://www.winbond.com/hq/support/online-learning/articles-item/safeguarding-boot-code-and-other-critical-data.html?__locale=en)

## Overview

The article explains standard NOR Flash block-protection controls and Winbond extensions that give designers finer control over protected regions. This matters especially for boot code: if it is lost or corrupted, the system may not start.

## Standard block protection

The standard BP0, BP1, and BP2 status-register bits provide eight protection sizes, from 1/64 to one-half of the memory array. As memory densities grow, the smallest standard protected region can be much larger than the boot code that needs protection.

## Finer-grained protection

The SEC status-register bit enables sector-level protection, with regions as small as 1/4096 of the array on the example W25Q128JV device. The TB bit selects whether protection is allocated from the top or bottom of the address array, accommodating systems with different boot locations.

The CMP bit complements the BP and SEC protection settings. This allows nearly the entire array to be protected when most stored code is fixed, while leaving a smaller portion available for data that may change.

## Takeaway

The described register extensions let designers protect small critical regions such as boot code, choose where the protected range sits, or protect most of the array when appropriate. These controls provide more flexibility than the older coarse block-protection sizes.