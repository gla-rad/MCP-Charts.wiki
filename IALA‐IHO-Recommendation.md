## Introduction

During the proceedings of the 2nd Joint IALA/IHO Workshop on S-100/S-200, Working Group 2 identified and recommended the need for a federated identity management and service discovery solution to support future maritime services. This is necessary for future e-Navigation services to be realized between the relevant authorities, but also allowing secure bi-directional data communication between shore and the ECDIS.

## Description of the Problem

A suitable platform that is able to provide the aforementioned benefits, is the Maritime Connectivity Plarform (MCP), recently endorsed by IALA. Up to this point however, there is no internationally recognized test-bed implementation which can be used utilized by both IALA and IHO member states, as well as equipment manufacturers, to facilitate the development and testing of new S-100 services, or assess the compliance the necessary equipment.

## Proposal

The [Member State] invites [IALA/IHO] to consider the relevant MCP documentation, as provided by IALA and the MCP Consortium such as [G-1161](https://raw.githubusercontent.com/IALAPublications/Guidelines/main/G1161%20Ed1.1%20Evaluation%20of%20Platforms%20for%20the%20Provision%20of%20Maritime%20Services%20June%202021.pdf) and [G-1183](https://www.iala-aism.org/product/g1183-provison-of-mcp-identities/). In addition [IALA/IHO] is invited to establish and maintain, for the purposes of further development and testing, a reference instance of the MCP platform.

The prototype of the reference implementation of the MCP platform is completely opensource and free to use and can be found in the relevant Github repositories:

* [https://github.com/maritimeconnectivity](https://github.com/maritimeconnectivity)

The MCP platform has been developed and is governed by the Maritime Connectivity Platform Consurtium (MCC). A [public demonstrator environment](https://maritimeconnectivity.net/testbed-reference-implementation) is already made available, hosted by the [Korea Research Institute of Ships and Ocean Engineering (KRISO)](https://kriso.re.kr/).

The most direct deployment method is the Kubernetes Helm script available in this online location:

* [https://artifacthub.io/packages/helm/mcp-charts/mcp](https://artifacthub.io/packages/helm/mcp-charts/mcp)

This software has been developed by the [Digital Incubator Initiative](https://digitalincubator.maritimeconnectivity.net/) and is currently maintained by the [GLA Research & Development Directorate (GRAD)](https://www.gla-rad.org/). Any alternative methodology and/or implementation however, can be utilized, as long as it conforms to the relevant IALA guidelines.

