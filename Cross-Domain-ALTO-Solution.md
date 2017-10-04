<!-- markdown-toc start - Don't edit this section. Run M-x markdown-toc-refresh-toc -->
**Table of Contents**

- [Overview](#overview)
- [Basic Functionality](#basic-functionality)
    - [Real-time Bandwidth Monitoring](#real-time-bandwidth-monitoring)
    - [Path Management and Lookup](#path-management-and-lookup)
    - [AS Next Hop Lookup](#as-next-hop-lookup)
- [ALTO Protocol Extensions](#alto-protocol-extensions)
    - [ALTO Protocol Extension: Path Vector](#alto-protocol-extension-path-vector)
    - [ALTO Protocol Extension: Flow-based Cost Query](#alto-protocol-extension-flow-based-cost-query)
- [ALTO in Cross-Domain Use Cases](#alto-in-cross-domain-use-cases)
    - [Inter-Domain Path Query](#inter-domain-path-query)
    - [Intra-Domain Resource Query](#intra-domain-resource-query)

<!-- markdown-toc end -->

This is a design document about how to apply ALTO to the cross-domain resource
optimization.

# Overview #

![TBD: Cross-Domain ALTO Architecture]()

# Basic Functionality #

In order to support cross-domain resource optimization, the system require the
following functionalities which should be provided by the platform (*e.g.* SDN
Controller).

## Real-time Bandwidth Monitoring ##

``` haskell
data Port = Port String
FetchBW :: Port -> Integer
```

## Path Management and Lookup ##

``` haskell
data FlowSpec = Flow String String String
LookupPath :: FlowSpec -> [String]
ElementProp :: String -> String -> a
```

## AS Next Hop Lookup ##

``` haskell
data ASSpec = ASHop String String
NextHop :: FlowSpec -> ASSpec
```

# ALTO Protocol Extensions #

The legacy ALTO protocol (which is published since 2014) has not met some
emerging network traffic optimization requirements.

## ALTO Protocol Extension: Path Vector ##

The cross-domain ALTO solution requires the ALTO protocol extension **Path
Vector** to extend the ALTO response schema for **Path Query** and **Resource
Query** functions.

The specification of Path Vector is as defined by the IETF
Internet-Draft
[draft-yang-alto-path-vector](https://datatracker.ietf.org/doc/draft-ietf-alto-path-vector/).

## ALTO Protocol Extension: Flow-based Cost Query ##

The cross-domain ALTO solution also requires the ALTO protocol extension
**Flow-based Cost Query** to extend the ALTO request schema.

The specification of FLow-based Cost Query is as defined by the IETF
Internet-Draft
[draft-gao-alto-fcs](https://datatracker.ietf.org/doc/draft-gao-alto-fcs/).

# ALTO in Cross-Domain Use Cases #

## Inter-Domain Path Query ##

**Schema:**

**Example:**

- Example Request

``` http
POST /xdom-alto/as-path/lookup
Host: as1.alto.example.com
Content-Length: [TBD]
Content-Type: application/alto-flowcostparams+json
Accept: application/alto-aggregation+json, application/alto-error+json

{
  "cost-type": {
    "cost-mode": "array",
    "cost-metric": "ane-path"
  },
  "flows": {
    "flow1": {
      "ipv4:source": "10.0.1.100",
      "ipv4:destination": "10.0.2.100",
      "as:ingress": null
    },
    "flow2": {
      "ipv4:source": "10.0.1.101",
      "ipv4:destination": "10.0.4.100",
      "as:ingress": null
    }
  }
}
```

- Example Response

``` http
HTTP/1.1 200 OK
Content-Length: [TBD]
Content-Type: application/alto-aggregation+json

{
  "meta": {
    "dependent-vtags": [
      {
        "resource-id": "demo-network-map",
        "tag": "75ed013b3cb58f896e839582504f622838ce670f"
      }
    ],
    "cost-type": {
      "cost-mode": "array",
      "cost-metric": "ane-path"
    },
    "vtag": {
      "resource-id": "cost-map-as-path",
      "tag": "27612897acf278ffu3287c284dd28841da78213",
      "query-id": "query1"
    }
  },
  "flow-cost-map": {
    "flow1": ["ane:as-link0", "ane:as-link1"],
    "flow2": ["ane:as-link0", "ane:as-link2", "ane:as-link3"]
  },
  "property-map": {
    "ane:as-link0": {
      "next-hop-as": "as1",
      "ingress-port": null,
      "availbw": Infinity
    },
    "ane:as-link1": {
      "next-hop-as": "as2",
      "ingress-port": "openflow2:1",
      "availbw": 100000000
    },
    "ane:as-link2": {
      "next-hop-as": "as3",
      "ingress-port": "openflow3:1",
      "availbw": 100000000
    },
    "ane:as-link3": {
      "next-hop-as": "as4",
      "ingress-port": "openflow4:1",
      "availbw": 100000000
    }
  }
}
```

- Multipart Supported Request (Optional)

``` http
POST /xdom-alto/as-path/lookup
Host: as1.alto.example.com
Content-Length: [TBD]
Content-Type: application/alto-flowcostparams+json
Accept: multipart/related, application/alto-flowcost+json,
        application/alto-propmap+json, application/alto-error+json

...
```

- Multipart Supported Response (Optional)

``` http
HTTP/1.1 200 OK
Content-Length: [TBD]
Content-Type: multipart/related; boundary=query-1

--query-1
Content-Type: application/alto-flowcost+json

{
  "meta": {
    "dependent-vtags": [
      {
        "resource-id": "demo-network-map",
        "tag": "75ed013b3cb58f896e839582504f622838ce670f"
      }
    ],
    "cost-type": {
      "cost-mode": "array",
      "cost-metric": "ane-path"
    },
    "vtag": {
      "resource-id": "cost-map-as-path",
      "tag": "27612897acf278ffu3287c284dd28841da78213",
      "query-id": "query1"

  },
  "flow-cost-map": {
    "flow1": ["ane:as-link0", "ane:as-link1"],
    "flow2": ["ane:as-link0", "ane:as-link2", "ane:as-link3"]
  }
}

--query-1
Content-Type: application/alto-propmap+json

{
  "property-map": {
    "ane:as-link0": {
      "next-hop-as": "as1",
      "ingress-port": null,
      "availbw": Infinity
    },
    "ane:as-link1": {
      "next-hop-as": "as2",
      "ingress-port": "openflow2:1",
      "availbw": 100000000
    },
    "ane:as-link2": {
      "next-hop-as": "as3",
      "ingress-port": "openflow3:1",
      "availbw": 100000000
    },
    "ane:as-link3": {
      "next-hop-as": "as4",
      "ingress-port": "openflow4:1",
      "availbw": 100000000
    }
  }
}
```

## Intra-Domain Resource Query ##

**Schema:**

**Example:**

- Example Request
- Example Response
