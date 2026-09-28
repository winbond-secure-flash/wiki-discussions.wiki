# White Paper: NIST SP 800-193 Resiliency

**Source:** [Winbond white paper](https://www.winbond.com/hq/support/online-learning/articles-item/NIST-SP800-193-Resiliency?__locale=en)

## Overview

NIST SP 800-193 describes platform firmware resilience in terms of protecting firmware and critical data from unauthorized changes, detecting corruption, and recovering to a trusted state. The white paper explains how Winbond Secure Flash is designed to provide a separate hardware-backed layer for these functions.

## Protection

The paper describes a root of trust, cryptographic write protection for flash regions, and authenticated firmware updates. The update process includes integrity and authenticity checks, rollback protection, and fail-safe image swapping.

## Detection

Secure Flash can perform automatic firmware integrity checks and provide hardware-based authentication of critical data. The paper describes a built-in SHA-256 engine for checking data without first copying it into system memory.

## Recovery

A protected fallback region can hold alternate firmware and be selected when the primary image fails an integrity check. Separate protected sections can also preserve critical data for recovery.

## Summary

The paper presents TrustME Secure Flash as a hardware implementation of the protect, detect, and recover goals in NIST SP 800-193, with standard NOR Flash compatibility intended to simplify adoption.