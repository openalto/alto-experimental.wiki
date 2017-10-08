The following YAML file presents the APIs for the cross-domain resource discovery process in Unicorn.

``` yaml
swagger: '2.0'
info:
  title: Unicorn API
  description: Cross-domain path and resource discovery
  version: "0.1.1"
# the domain of the service
host: unicorn.example.com
# array of all schemes that your API supports
schemes:
  - http
# will be prefixed to all paths
basePath: /v1
produces:
  - application/json
paths:
  /pathQuery:
    post:
      description: "query the ingress point of the next domain"
      consumes:
      - "application/json"
      produces:
      - "application/json"
      parameters:
      - in: "body"
        name: "query-set"
        description: "a set of path queries"
        required: true
        schema:
          $ref: "#/definitions/QueryRequests"
      responses:
        200:
          description: Success
          schema:
            $ref: "#/definitions/PathQueryResponse"
        default:
          description: Error
          schema:
            $ref: "#/definitions/ErrorResponse"
            
  /resourceQuery:
    post:
      description: "query the resource availability of the current domain for a given set of flows"
      consumes:
      - "application/json"
      produces:
      - "application/json"
      parameters:
      - in: "body"
        name: "query-set"
        description: "a set of resource queries"
        required: true
        schema:
          $ref: "#/definitions/QueryRequests"
      responses:
        200:
          description: Success
          schema:
            $ref: "#/definitions/ResourceQueryResponse"
        default:
          description: Error
          schema:
            $ref: "#/definitions/ErrorResponse"
            
definitions:
  Ipv4Addr:
    allOf:
      - type: string
        pattern: ^(([0-9]|[1-9][0-9]|1[0-9]{2}|2[0-4][0-9]|25[0-5])\.){3}([0-9]|[1-9][0-9]|1[0-9]{2}|2[0-4][0-9]|25[0-5])$
      - type: 'null'
  NextIngressPath:
    type: array
    items:
      $ref: "#/definitions/Ipv4Addr"
  PortNumber:
    type: string
    pattern: (?:6553[0-5]|655[0-2][0-9]|65[0-4][0-9]{2}|6[0-4][0-9]{3}|[1-5][0-9]{4}|[1-9][0-9]{1,3}|[0-9])$
  FlowSpec:
    type: object
    required: [dstIP]
    properties:
      dstIP:
        $ref: "#/definitions/Ipv4Addr"
      srcIP:
        $ref: "#/definitions/Ipv4Addr"
      srcPort:
        $ref: "#/definitions/PortNumber"
      dstPort:
        $ref: "#/definitions/PortNumber"
      protocol:
        type: string
  QueryDesc:
    type: object
    required: [flow, ingress-point]
    properties:
      flow:
        $ref: "#/definitions/FlowSpec"
      ingress-point:
        $ref: "#/definitions/Ipv4Addr"
  ANE:
    type: object
    required: [availbw]
    properties:
      availbw:
        type: integer
        format: int32
  ANEFlowCoefficient:
    type: object
    required: [flowid, coefficient]
    properties:
      flowid:
        type: integer
        format: int32
      coefficient:
        type: number
        format: double
  ANEFlowVector:
    type: array
    items: 
      $ref: "#/definitions/ANEFlowCoefficient"
  QueryRequests:
    type: array
    description: each item provides the specifications of a flow and from where it will enter the current domain.
    items:
      $ref: "#/definitions/QueryDesc"
  PathQueryResponse:
    type: array
    description: each item represents the ingress point from where the corresponding flow should enter the next domain.
    items: 
      $ref: "#/definitions/NextIngressPath"
  ResourceQueryResponse:
    type: object
    required: [ane-matrix, anes]
    properties:
      ane-matrix:
        type: array
        items: 
          $ref: "#/definitions/ANEFlowVector"
      anes:
        type: array
        items: 
          $ref: "#/definitions/ANE"
  ErrorResponse:
    properties:
      meta:
        properties:
          code:
            enum:
            - E_SYNTAX
            - E_MISSING_FIELD
            - E_INVALID_FIELD_TYPE
            - E_INVALID_FIELD_VALUE
          message:
            description: Provides the details of the error
            type: string
        required:
        - code
        type: object
```