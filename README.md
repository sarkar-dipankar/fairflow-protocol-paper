# FairFlow Protocol: Equitable Maximal Extractable Value (MEV) mitigation in Ethereum

[![License](https://img.shields.io/github/license/sarkar-dipankar/fairflow-protocol-paper)](License.txt)

Author: [Dipankar Sarkar](https://www.dipankar.name/)

Ethereum has become a popular platform for decentralized applications (dApps) due to its powerful smart contract capabilities. Nevertheless, Maximal Extractable Value (MEV) has been a major issue in the Ethereum ecosystem, with considerable implications for the platform's functioning and integrity. This paper introduces the FairFlow protocol, a new system created to address the MEV problem within Ethereum's existing infrastructure. The protocol seeks to create a fairer environment, preventing miners or validators from taking advantage of the system, and safeguarding user data. The combination of auction-based block space allocation and randomized transaction ordering significantly reduces the possibility of MEV exploitation.

Arxiv: https://arxiv.org/abs/2312.12654

PDF: https://arxiv.org/pdf/2312.12654.pdf

## Releasing

1. Update `CHANGELOG.md`: move the `[Unreleased]` entries under a new `## [X.Y.Z] - YYYY-MM-DD` heading.
2. Tag the release commit `vX.Y.Z` and push the tag (`git tag vX.Y.Z && git push origin vX.Y.Z`).
3. The Release workflow publishes a GitHub Release with that changelog section as its notes. It fails if the section is missing.
