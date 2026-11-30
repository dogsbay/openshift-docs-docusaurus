---
title: "Endpoints [v1]"
sidebar_position: 12
---

# Endpoints \[v1\]

<a id="endpoints-v1"></a>

Description
: Endpoints is a collection of endpoints that implement the actual service. Example:

  ```
     Name: "mysvc",
     Subsets: [
       {
         Addresses: [{"ip": "10.10.1.1"}, {"ip": "10.10.2.2"}],
         Ports: [{"name": "a", "port": 8675}, {"name": "b", "port": 309}]
       },
       {
         Addresses: [{"ip": "10.10.3.3"}],
         Ports: [{"name": "a", "port": 93}, {"name": "b", "port": 76}]
       },
    ]
  ```

  Endpoints is a legacy API and does not contain information about all Service features. Use discoveryv1.EndpointSlice for complete information about Service endpoints.

  Deprecated: This API is deprecated in v1.33+. Use discoveryv1.EndpointSlice.

Type
: ```
  `object`
  ```

## Specification {#_specification}

| Property | Type | Description |
| --- | --- | --- |
| `apiVersion` | `string` | APIVersion defines the versioned schema of this representation of an object. Servers should convert recognized schemas to the latest internal value, and may reject unrecognized values. More info: https://git.k8s.io/community/contributors/devel/sig-architecture/api-conventions.md#resources |
| `kind` | `string` | Kind is a string value representing the REST resource this object represents. Servers may infer this from the endpoint the client submits requests to. Cannot be updated. In CamelCase. More info: https://git.k8s.io/community/contributors/devel/sig-architecture/api-conventions.md#types-kinds |
| `metadata` | [`ObjectMeta`](/docs/rest_api/objects#io-k8s-apimachinery-pkg-apis-meta-v1-ObjectMeta) | Standard object’s metadata. More info: https://git.k8s.io/community/contributors/devel/sig-architecture/api-conventions.md#metadata |
| `subsets` | `array` | The set of all endpoints is the union of all subsets. Addresses are placed into subsets according to the IPs they share. A single address with multiple ports, some of which are ready and some of which are not (because they come from different containers) will result in the address being displayed in different subsets for the different ports. No address will appear in both Addresses and NotReadyAddresses in the same subset. Sets of addresses and ports that comprise a service. |
| `subsets[]` | `object` | EndpointSubset is a group of addresses with a common set of ports. The expanded set of endpoints is the Cartesian product of Addresses x Ports. For example, given:<br>	&#123; 	  Addresses: \[&#123;"ip": "10.10.1.1"&#125;, &#123;"ip": "10.10.2.2"&#125;\], 	  Ports:     \[&#123;"name": "a", "port": 8675&#125;, &#123;"name": "b", "port": 309&#125;\] 	&#125;<br>The resulting set of endpoints can be viewed as:<br>	a: \[ 10.10.1.1:8675, 10.10.2.2:8675 \], 	b: \[ 10.10.1.1:309, 10.10.2.2:309 \]<br>Deprecated: This API is deprecated in v1.33+. |

### .subsets {#_subsets}

Description
: The set of all endpoints is the union of all subsets. Addresses are placed into subsets according to the IPs they share. A single address with multiple ports, some of which are ready and some of which are not (because they come from different containers) will result in the address being displayed in different subsets for the different ports. No address will appear in both Addresses and NotReadyAddresses in the same subset. Sets of addresses and ports that comprise a service.

Type
: ```
  `array`
  ```

### .subsets\[\] {#_subsets_2}

Description
: EndpointSubset is a group of addresses with a common set of ports. The expanded set of endpoints is the Cartesian product of Addresses x Ports. For example, given:

  ```
    {
      Addresses: [{"ip": "10.10.1.1"}, {"ip": "10.10.2.2"}],
      Ports:     [{"name": "a", "port": 8675}, {"name": "b", "port": 309}]
    }
  ```

  The resulting set of endpoints can be viewed as:

  ```
    a: [ 10.10.1.1:8675, 10.10.2.2:8675 ],
    b: [ 10.10.1.1:309, 10.10.2.2:309 ]
  ```

  Deprecated: This API is deprecated in v1.33+.

Type
: ```
  `object`
  ```

| Property | Type | Description |
| --- | --- | --- |
| `addresses` | `array` | IP addresses which offer the related ports that are marked as ready. These endpoints should be considered safe for load balancers and clients to utilize. |
| `addresses[]` | `object` | EndpointAddress is a tuple that describes single IP address. Deprecated: This API is deprecated in v1.33+. |
| `notReadyAddresses` | `array` | IP addresses which offer the related ports but are not currently marked as ready because they have not yet finished starting, have recently failed a readiness check, or have recently failed a liveness check. |
| `notReadyAddresses[]` | `object` | EndpointAddress is a tuple that describes single IP address. Deprecated: This API is deprecated in v1.33+. |
| `ports` | `array` | Port numbers available on the related IP addresses. |
| `ports[]` | `object` | EndpointPort is a tuple that describes a single port. Deprecated: This API is deprecated in v1.33+. |

### .subsets\[\].addresses {#_subsets_addresses}

Description
: IP addresses which offer the related ports that are marked as ready. These endpoints should be considered safe for load balancers and clients to utilize.

Type
: ```
  `array`
  ```

### .subsets\[\].addresses\[\] {#_subsets_addresses_2}

Description
: EndpointAddress is a tuple that describes single IP address. Deprecated: This API is deprecated in v1.33+.

Type
: ```
  `object`
  ```

Required
: - `ip`

| Property | Type | Description |
| --- | --- | --- |
| `hostname` | `string` | The Hostname of this endpoint |
| `ip` | `string` | The IP of this endpoint. May not be loopback (127.0.0.0/8 or ::1), link-local (169.254.0.0/16 or fe80::/10), or link-local multicast (224.0.0.0/24 or ff02::/16). |
| `nodeName` | `string` | Optional: Node hosting this endpoint. This can be used to determine endpoints local to a node. |
| `targetRef` | `object` | ObjectReference contains enough information to let you inspect or modify the referred object. |

### .subsets\[\].addresses\[\].targetRef {#_subsets_addresses_targetref}

Description
: ObjectReference contains enough information to let you inspect or modify the referred object.

Type
: ```
  `object`
  ```

| Property | Type | Description |
| --- | --- | --- |
| `apiVersion` | `string` | API version of the referent. |
| `fieldPath` | `string` | If referring to a piece of an object instead of an entire object, this string should contain a valid JSON/Go field access statement, such as desiredState.manifest.containers\[2\]. For example, if the object reference is to a container within a pod, this would take on a value like: "spec.containers&#123;name&#125;" (where "name" refers to the name of the container that triggered the event) or if no container name is specified "spec.containers\[2\]" (container with index 2 in this pod). This syntax is chosen only to have some well-defined way of referencing a part of an object. |
| `kind` | `string` | Kind of the referent. More info: https://git.k8s.io/community/contributors/devel/sig-architecture/api-conventions.md#types-kinds |
| `name` | `string` | Name of the referent. More info: https://kubernetes.io/docs/concepts/overview/working-with-objects/names/#names |
| `namespace` | `string` | Namespace of the referent. More info: https://kubernetes.io/docs/concepts/overview/working-with-objects/namespaces/ |
| `resourceVersion` | `string` | Specific resourceVersion to which this reference is made, if any. More info: https://git.k8s.io/community/contributors/devel/sig-architecture/api-conventions.md#concurrency-control-and-consistency |
| `uid` | `string` | UID of the referent. More info: https://kubernetes.io/docs/concepts/overview/working-with-objects/names/#uids |

### .subsets\[\].notReadyAddresses {#_subsets_notreadyaddresses}

Description
: IP addresses which offer the related ports but are not currently marked as ready because they have not yet finished starting, have recently failed a readiness check, or have recently failed a liveness check.

Type
: ```
  `array`
  ```

### .subsets\[\].notReadyAddresses\[\] {#_subsets_notreadyaddresses_2}

Description
: EndpointAddress is a tuple that describes single IP address. Deprecated: This API is deprecated in v1.33+.

Type
: ```
  `object`
  ```

Required
: - `ip`

| Property | Type | Description |
| --- | --- | --- |
| `hostname` | `string` | The Hostname of this endpoint |
| `ip` | `string` | The IP of this endpoint. May not be loopback (127.0.0.0/8 or ::1), link-local (169.254.0.0/16 or fe80::/10), or link-local multicast (224.0.0.0/24 or ff02::/16). |
| `nodeName` | `string` | Optional: Node hosting this endpoint. This can be used to determine endpoints local to a node. |
| `targetRef` | `object` | ObjectReference contains enough information to let you inspect or modify the referred object. |

### .subsets\[\].notReadyAddresses\[\].targetRef {#_subsets_notreadyaddresses_targetref}

Description
: ObjectReference contains enough information to let you inspect or modify the referred object.

Type
: ```
  `object`
  ```

| Property | Type | Description |
| --- | --- | --- |
| `apiVersion` | `string` | API version of the referent. |
| `fieldPath` | `string` | If referring to a piece of an object instead of an entire object, this string should contain a valid JSON/Go field access statement, such as desiredState.manifest.containers\[2\]. For example, if the object reference is to a container within a pod, this would take on a value like: "spec.containers&#123;name&#125;" (where "name" refers to the name of the container that triggered the event) or if no container name is specified "spec.containers\[2\]" (container with index 2 in this pod). This syntax is chosen only to have some well-defined way of referencing a part of an object. |
| `kind` | `string` | Kind of the referent. More info: https://git.k8s.io/community/contributors/devel/sig-architecture/api-conventions.md#types-kinds |
| `name` | `string` | Name of the referent. More info: https://kubernetes.io/docs/concepts/overview/working-with-objects/names/#names |
| `namespace` | `string` | Namespace of the referent. More info: https://kubernetes.io/docs/concepts/overview/working-with-objects/namespaces/ |
| `resourceVersion` | `string` | Specific resourceVersion to which this reference is made, if any. More info: https://git.k8s.io/community/contributors/devel/sig-architecture/api-conventions.md#concurrency-control-and-consistency |
| `uid` | `string` | UID of the referent. More info: https://kubernetes.io/docs/concepts/overview/working-with-objects/names/#uids |

### .subsets\[\].ports {#_subsets_ports}

Description
: Port numbers available on the related IP addresses.

Type
: ```
  `array`
  ```

### .subsets\[\].ports\[\] {#_subsets_ports_2}

Description
: EndpointPort is a tuple that describes a single port. Deprecated: This API is deprecated in v1.33+.

Type
: ```
  `object`
  ```

Required
: - `port`

| Property | Type | Description |
| --- | --- | --- |
| `appProtocol` | `string` | The application protocol for this port. This is used as a hint for implementations to offer richer behavior for protocols that they understand. This field follows standard Kubernetes label syntax. Valid values are either:<br>\* Un-prefixed protocol names - reserved for IANA standard service names (as per RFC-6335 and https://www.iana.org/assignments/service-names).<br>\* Kubernetes-defined prefixed names:   \* 'kubernetes.io/h2c' - HTTP/2 prior knowledge over cleartext as described in https://www.rfc-editor.org/rfc/rfc9113.html#name-starting-http-2-with-prior-   \* 'kubernetes.io/ws'  - WebSocket over cleartext as described in https://www.rfc-editor.org/rfc/rfc6455   \* 'kubernetes.io/wss' - WebSocket over TLS as described in https://www.rfc-editor.org/rfc/rfc6455<br>\* Other protocols should use implementation-defined prefixed names such as mycompany.com/my-custom-protocol. |
| `name` | `string` | The name of this port.  This must match the 'name' field in the corresponding ServicePort. Must be a DNS_LABEL. Optional only if one port is defined. |
| `port` | `integer` | The port number of the endpoint. |
| `protocol` | `string` | The IP protocol for this port. Must be UDP, TCP, or SCTP. Default is TCP.<br>Possible enum values:  - `"SCTP"` is the SCTP protocol.  - `"TCP"` is the TCP protocol.  - `"UDP"` is the UDP protocol. |

## API endpoints {#_api_endpoints}

The following API endpoints are available:

- `/api/v1/endpoints`
  - `GET`: list or watch objects of kind Endpoints
- `/api/v1/watch/endpoints`
  - `GET`: watch individual changes to a list of Endpoints. deprecated: use the 'watch' parameter with a list operation instead.
- `/api/v1/namespaces/{namespace}/endpoints`
  - `DELETE`: delete collection of Endpoints
  - `GET`: list or watch objects of kind Endpoints
  - `POST`: create Endpoints
- `/api/v1/watch/namespaces/{namespace}/endpoints`
  - `GET`: watch individual changes to a list of Endpoints. deprecated: use the 'watch' parameter with a list operation instead.
- `/api/v1/namespaces/{namespace}/endpoints/{name}`
  - `DELETE`: delete Endpoints
  - `GET`: read the specified Endpoints
  - `PATCH`: partially update the specified Endpoints
  - `PUT`: replace the specified Endpoints
- `/api/v1/watch/namespaces/{namespace}/endpoints/{name}`
  - `GET`: watch changes to an object of kind Endpoints. deprecated: use the 'watch' parameter with a list operation instead, filtered to a single item with the 'fieldSelector' parameter.

### /api/v1/endpoints {#_apiv1endpoints}

HTTP method
: ```
  `GET`
  ```

Description
: ```
  list or watch objects of kind Endpoints
  ```

**HTTP responses**

| HTTP code | Reponse body |
| --- | --- |
| 200 - OK | [`EndpointsList`](/docs/rest_api/objects#io-k8s-api-core-v1-EndpointsList) schema |
| 401 - Unauthorized | Empty |

### /api/v1/watch/endpoints {#_apiv1watchendpoints}

HTTP method
: ```
  `GET`
  ```

Description
: ```
  watch individual changes to a list of Endpoints. deprecated: use the &#x27;watch&#x27; parameter with a list operation instead.
  ```

**HTTP responses**

| HTTP code | Reponse body |
| --- | --- |
| 200 - OK | [`WatchEvent`](/docs/rest_api/objects#io-k8s-apimachinery-pkg-apis-meta-v1-WatchEvent) schema |
| 401 - Unauthorized | Empty |

### /api/v1/namespaces/&#123;namespace&#125;/endpoints {#_apiv1namespacesnamespaceendpoints}

HTTP method
: ```
  `DELETE`
  ```

Description
: ```
  delete collection of Endpoints
  ```

**Query parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `dryRun` | `string` | When present, indicates that modifications should not be persisted. An invalid or unrecognized dryRun directive will result in an error response and no further processing of the request. Valid values are: - All: all dry run stages will be processed |

**HTTP responses**

| HTTP code | Reponse body |
| --- | --- |
| 200 - OK | [`Status`](/docs/rest_api/objects#io-k8s-apimachinery-pkg-apis-meta-v1-Status) schema |
| 401 - Unauthorized | Empty |

HTTP method
: ```
  `GET`
  ```

Description
: ```
  list or watch objects of kind Endpoints
  ```

**HTTP responses**

| HTTP code | Reponse body |
| --- | --- |
| 200 - OK | [`EndpointsList`](/docs/rest_api/objects#io-k8s-api-core-v1-EndpointsList) schema |
| 401 - Unauthorized | Empty |

HTTP method
: ```
  `POST`
  ```

Description
: ```
  create Endpoints
  ```

**Query parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `dryRun` | `string` | When present, indicates that modifications should not be persisted. An invalid or unrecognized dryRun directive will result in an error response and no further processing of the request. Valid values are: - All: all dry run stages will be processed |
| `fieldValidation` | `string` | fieldValidation instructs the server on how to handle objects in the request (POST/PUT/PATCH) containing unknown or duplicate fields. Valid values are: - Ignore: This will ignore any unknown fields that are silently dropped from the object, and will ignore all but the last duplicate field that the decoder encounters. This is the default behavior prior to v1.23. - Warn: This will send a warning via the standard warning response header for each unknown field that is dropped from the object, and for each duplicate field that is encountered. The request will still succeed if there are no other errors, and will only persist the last of any duplicate fields. This is the default in v1.23+ - Strict: This will fail the request with a BadRequest error if any unknown fields would be dropped from the object, or if any duplicate fields are present. The error returned from the server will contain all unknown and duplicate fields encountered. |

**Body parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `body` | [`Endpoints`](/docs/rest_api/network_apis/endpoints-v1#endpoints-v1) schema |  |

**HTTP responses**

| HTTP code | Reponse body |
| --- | --- |
| 200 - OK | [`Endpoints`](/docs/rest_api/network_apis/endpoints-v1#endpoints-v1) schema |
| 201 - Created | [`Endpoints`](/docs/rest_api/network_apis/endpoints-v1#endpoints-v1) schema |
| 202 - Accepted | [`Endpoints`](/docs/rest_api/network_apis/endpoints-v1#endpoints-v1) schema |
| 401 - Unauthorized | Empty |

### /api/v1/watch/namespaces/&#123;namespace&#125;/endpoints {#_apiv1watchnamespacesnamespaceendpoints}

HTTP method
: ```
  `GET`
  ```

Description
: ```
  watch individual changes to a list of Endpoints. deprecated: use the &#x27;watch&#x27; parameter with a list operation instead.
  ```

**HTTP responses**

| HTTP code | Reponse body |
| --- | --- |
| 200 - OK | [`WatchEvent`](/docs/rest_api/objects#io-k8s-apimachinery-pkg-apis-meta-v1-WatchEvent) schema |
| 401 - Unauthorized | Empty |

### /api/v1/namespaces/&#123;namespace&#125;/endpoints/&#123;name&#125; {#_apiv1namespacesnamespaceendpointsname}

**Global path parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `name` | `string` | name of the Endpoints |

HTTP method
: ```
  `DELETE`
  ```

Description
: ```
  delete Endpoints
  ```

**Query parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `dryRun` | `string` | When present, indicates that modifications should not be persisted. An invalid or unrecognized dryRun directive will result in an error response and no further processing of the request. Valid values are: - All: all dry run stages will be processed |

**HTTP responses**

| HTTP code | Reponse body |
| --- | --- |
| 200 - OK | [`Status`](/docs/rest_api/objects#io-k8s-apimachinery-pkg-apis-meta-v1-Status) schema |
| 202 - Accepted | [`Status`](/docs/rest_api/objects#io-k8s-apimachinery-pkg-apis-meta-v1-Status) schema |
| 401 - Unauthorized | Empty |

HTTP method
: ```
  `GET`
  ```

Description
: ```
  read the specified Endpoints
  ```

**HTTP responses**

| HTTP code | Reponse body |
| --- | --- |
| 200 - OK | [`Endpoints`](/docs/rest_api/network_apis/endpoints-v1#endpoints-v1) schema |
| 401 - Unauthorized | Empty |

HTTP method
: ```
  `PATCH`
  ```

Description
: ```
  partially update the specified Endpoints
  ```

**Query parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `dryRun` | `string` | When present, indicates that modifications should not be persisted. An invalid or unrecognized dryRun directive will result in an error response and no further processing of the request. Valid values are: - All: all dry run stages will be processed |
| `fieldValidation` | `string` | fieldValidation instructs the server on how to handle objects in the request (POST/PUT/PATCH) containing unknown or duplicate fields. Valid values are: - Ignore: This will ignore any unknown fields that are silently dropped from the object, and will ignore all but the last duplicate field that the decoder encounters. This is the default behavior prior to v1.23. - Warn: This will send a warning via the standard warning response header for each unknown field that is dropped from the object, and for each duplicate field that is encountered. The request will still succeed if there are no other errors, and will only persist the last of any duplicate fields. This is the default in v1.23+ - Strict: This will fail the request with a BadRequest error if any unknown fields would be dropped from the object, or if any duplicate fields are present. The error returned from the server will contain all unknown and duplicate fields encountered. |

**HTTP responses**

| HTTP code | Reponse body |
| --- | --- |
| 200 - OK | [`Endpoints`](/docs/rest_api/network_apis/endpoints-v1#endpoints-v1) schema |
| 201 - Created | [`Endpoints`](/docs/rest_api/network_apis/endpoints-v1#endpoints-v1) schema |
| 401 - Unauthorized | Empty |

HTTP method
: ```
  `PUT`
  ```

Description
: ```
  replace the specified Endpoints
  ```

**Query parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `dryRun` | `string` | When present, indicates that modifications should not be persisted. An invalid or unrecognized dryRun directive will result in an error response and no further processing of the request. Valid values are: - All: all dry run stages will be processed |
| `fieldValidation` | `string` | fieldValidation instructs the server on how to handle objects in the request (POST/PUT/PATCH) containing unknown or duplicate fields. Valid values are: - Ignore: This will ignore any unknown fields that are silently dropped from the object, and will ignore all but the last duplicate field that the decoder encounters. This is the default behavior prior to v1.23. - Warn: This will send a warning via the standard warning response header for each unknown field that is dropped from the object, and for each duplicate field that is encountered. The request will still succeed if there are no other errors, and will only persist the last of any duplicate fields. This is the default in v1.23+ - Strict: This will fail the request with a BadRequest error if any unknown fields would be dropped from the object, or if any duplicate fields are present. The error returned from the server will contain all unknown and duplicate fields encountered. |

**Body parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `body` | [`Endpoints`](/docs/rest_api/network_apis/endpoints-v1#endpoints-v1) schema |  |

**HTTP responses**

| HTTP code | Reponse body |
| --- | --- |
| 200 - OK | [`Endpoints`](/docs/rest_api/network_apis/endpoints-v1#endpoints-v1) schema |
| 201 - Created | [`Endpoints`](/docs/rest_api/network_apis/endpoints-v1#endpoints-v1) schema |
| 401 - Unauthorized | Empty |

### /api/v1/watch/namespaces/&#123;namespace&#125;/endpoints/&#123;name&#125; {#_apiv1watchnamespacesnamespaceendpointsname}

**Global path parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `name` | `string` | name of the Endpoints |

HTTP method
: ```
  `GET`
  ```

Description
: ```
  watch changes to an object of kind Endpoints. deprecated: use the &#x27;watch&#x27; parameter with a list operation instead, filtered to a single item with the &#x27;fieldSelector&#x27; parameter.
  ```

**HTTP responses**

| HTTP code | Reponse body |
| --- | --- |
| 200 - OK | [`WatchEvent`](/docs/rest_api/objects#io-k8s-apimachinery-pkg-apis-meta-v1-WatchEvent) schema |
| 401 - Unauthorized | Empty |
