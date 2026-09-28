# A New Architecture for the Provision of Secure Storage Offers Higher Capacity at Lower Cost

**Source:** [Winbond Technical Articles](https://www.winbond.com/hq/support/online-learning/articles-item/new-secure-storage-offers-higher-capacity-at-lower-cost.html?__locale=en)

## Overview

The article describes a manufacturing mismatch that affects secure storage in embedded systems. Advanced application processors use leading-edge fabrication processes, while embedded NOR Flash has lagged behind; the article notes that NOR Flash was then available in embedded devices fabricated at 40 nm or earlier. As a result, secure boot code, application code, and sensitive data often need external storage.

## Secure storage requirements

The need for external secure storage has grown as embedded systems connect to the Internet of Things and face network-borne attacks. The article discusses the tradeoff between secure elements and the larger storage capacity needed to protect code and data in processor-based systems.

## Architectural motivation

The paper's focus is providing secure storage capacity at lower cost, rather than relying only on secure storage embedded in the application processor. The choice of external secure memory is shaped by the processor's fabrication technology, the capacity required for protected payloads, and system cost.

## Takeaway

As secure code and data payloads grow, designers need storage architectures that balance protection, capacity, and cost. The article explains why a separate secure memory device can fill the gap left by advanced processors that do not include embedded NOR Flash.