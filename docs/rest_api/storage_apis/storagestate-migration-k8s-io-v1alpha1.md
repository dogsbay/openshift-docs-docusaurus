---
title: "StorageState [migration.k8s.io/v1alpha1]"
sidebar_position: 8
---

# StorageState \[migration.k8s.io/v1alpha1\] {#storagestate-migration-k8s-io-v1alpha1}

<a id="storagestate-migration-k8s-io-v1alpha1"></a>

Description
: The state of the storage of a specific resource.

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
| `spec` | `object` | Specification of the storage state. |
| `status` | `object` | Status of the storage state. |

### .spec {#_spec}

Description
: Specification of the storage state.

Type
: ```
  `object`
  ```

| Property | Type | Description |
| --- | --- | --- |
| `resource` | `object` | The resource this storageState is about. |

### .spec.resource {#_spec_resource}

Description
: The resource this storageState is about.

Type
: ```
  `object`
  ```

| Property | Type | Description |
| --- | --- | --- |
| `group` | `string` | The name of the group. |
| `resource` | `string` | The name of the resource. |

### .status {#_status}

Description
: Status of the storage state.

Type
: ```
  `object`
  ```

| Property | Type | Description |
| --- | --- | --- |
| `currentStorageVersionHash` | `string` | The hash value of the current storage version, as shown in the discovery document served by the API server. Storage Version is the version to which objects are converted to before persisted. |
| `lastHeartbeatTime` | `string` | LastHeartbeatTime is the last time the storage migration triggering controller checks the storage version hash of this resource in the discovery document and updates this field. |
| `persistedStorageVersionHashes` | `array (string)` | The hash values of storage versions that persisted instances of spec.resource might still be encoded in. "Unknown" is a valid value in the list, and is the default value. It is not safe to upgrade or downgrade to an apiserver binary that does not support all versions listed in this field, or if "Unknown" is listed. Once the storage version migration for this resource has completed, the value of this field is refined to only contain the currentStorageVersionHash. Once the apiserver has changed the storage version, the new storage version is appended to the list. |

## API endpoints {#_api_endpoints}

The following API endpoints are available:

- `/apis/migration.k8s.io/v1alpha1/storagestates`
  - `DELETE`: delete collection of StorageState
  - `GET`: list objects of kind StorageState
  - `POST`: create a StorageState
- `/apis/migration.k8s.io/v1alpha1/storagestates/{name}`
  - `DELETE`: delete a StorageState
  - `GET`: read the specified StorageState
  - `PATCH`: partially update the specified StorageState
  - `PUT`: replace the specified StorageState
- `/apis/migration.k8s.io/v1alpha1/storagestates/{name}/status`
  - `GET`: read status of the specified StorageState
  - `PATCH`: partially update status of the specified StorageState
  - `PUT`: replace status of the specified StorageState

### /apis/migration.k8s.io/v1alpha1/storagestates {#_apismigration_k8s_iov1alpha1storagestates}

HTTP method
: ```
  `DELETE`
  ```

Description
: ```
  delete collection of StorageState
  ```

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
  list objects of kind StorageState
  ```

**HTTP responses**

| HTTP code | Reponse body |
| --- | --- |
| 200 - OK | [`StorageStateList`](/docs/rest_api/objects#io-k8s-migration-v1alpha1-StorageStateList) schema |
| 401 - Unauthorized | Empty |

HTTP method
: ```
  `POST`
  ```

Description
: ```
  create a StorageState
  ```

**Query parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `dryRun` | `string` | When present, indicates that modifications should not be persisted. An invalid or unrecognized dryRun directive will result in an error response and no further processing of the request. Valid values are: - All: all dry run stages will be processed |
| `fieldValidation` | `string` | fieldValidation instructs the server on how to handle objects in the request (POST/PUT/PATCH) containing unknown or duplicate fields. Valid values are: - Ignore: This will ignore any unknown fields that are silently dropped from the object, and will ignore all but the last duplicate field that the decoder encounters. This is the default behavior prior to v1.23. - Warn: This will send a warning via the standard warning response header for each unknown field that is dropped from the object, and for each duplicate field that is encountered. The request will still succeed if there are no other errors, and will only persist the last of any duplicate fields. This is the default in v1.23+ - Strict: This will fail the request with a BadRequest error if any unknown fields would be dropped from the object, or if any duplicate fields are present. The error returned from the server will contain all unknown and duplicate fields encountered. |

**Body parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `body` | [`StorageState`](/docs/rest_api/storage_apis/storagestate-migration-k8s-io-v1alpha1#storagestate-migration-k8s-io-v1alpha1) schema |  |

**HTTP responses**

| HTTP code | Reponse body |
| --- | --- |
| 200 - OK | [`StorageState`](/docs/rest_api/storage_apis/storagestate-migration-k8s-io-v1alpha1#storagestate-migration-k8s-io-v1alpha1) schema |
| 201 - Created | [`StorageState`](/docs/rest_api/storage_apis/storagestate-migration-k8s-io-v1alpha1#storagestate-migration-k8s-io-v1alpha1) schema |
| 202 - Accepted | [`StorageState`](/docs/rest_api/storage_apis/storagestate-migration-k8s-io-v1alpha1#storagestate-migration-k8s-io-v1alpha1) schema |
| 401 - Unauthorized | Empty |

### /apis/migration.k8s.io/v1alpha1/storagestates/&#123;name&#125; {#_apismigration_k8s_iov1alpha1storagestatesname}

**Global path parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `name` | `string` | name of the StorageState |

HTTP method
: ```
  `DELETE`
  ```

Description
: ```
  delete a StorageState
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
  read the specified StorageState
  ```

**HTTP responses**

| HTTP code | Reponse body |
| --- | --- |
| 200 - OK | [`StorageState`](/docs/rest_api/storage_apis/storagestate-migration-k8s-io-v1alpha1#storagestate-migration-k8s-io-v1alpha1) schema |
| 401 - Unauthorized | Empty |

HTTP method
: ```
  `PATCH`
  ```

Description
: ```
  partially update the specified StorageState
  ```

**Query parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `dryRun` | `string` | When present, indicates that modifications should not be persisted. An invalid or unrecognized dryRun directive will result in an error response and no further processing of the request. Valid values are: - All: all dry run stages will be processed |
| `fieldValidation` | `string` | fieldValidation instructs the server on how to handle objects in the request (POST/PUT/PATCH) containing unknown or duplicate fields. Valid values are: - Ignore: This will ignore any unknown fields that are silently dropped from the object, and will ignore all but the last duplicate field that the decoder encounters. This is the default behavior prior to v1.23. - Warn: This will send a warning via the standard warning response header for each unknown field that is dropped from the object, and for each duplicate field that is encountered. The request will still succeed if there are no other errors, and will only persist the last of any duplicate fields. This is the default in v1.23+ - Strict: This will fail the request with a BadRequest error if any unknown fields would be dropped from the object, or if any duplicate fields are present. The error returned from the server will contain all unknown and duplicate fields encountered. |

**HTTP responses**

| HTTP code | Reponse body |
| --- | --- |
| 200 - OK | [`StorageState`](/docs/rest_api/storage_apis/storagestate-migration-k8s-io-v1alpha1#storagestate-migration-k8s-io-v1alpha1) schema |
| 401 - Unauthorized | Empty |

HTTP method
: ```
  `PUT`
  ```

Description
: ```
  replace the specified StorageState
  ```

**Query parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `dryRun` | `string` | When present, indicates that modifications should not be persisted. An invalid or unrecognized dryRun directive will result in an error response and no further processing of the request. Valid values are: - All: all dry run stages will be processed |
| `fieldValidation` | `string` | fieldValidation instructs the server on how to handle objects in the request (POST/PUT/PATCH) containing unknown or duplicate fields. Valid values are: - Ignore: This will ignore any unknown fields that are silently dropped from the object, and will ignore all but the last duplicate field that the decoder encounters. This is the default behavior prior to v1.23. - Warn: This will send a warning via the standard warning response header for each unknown field that is dropped from the object, and for each duplicate field that is encountered. The request will still succeed if there are no other errors, and will only persist the last of any duplicate fields. This is the default in v1.23+ - Strict: This will fail the request with a BadRequest error if any unknown fields would be dropped from the object, or if any duplicate fields are present. The error returned from the server will contain all unknown and duplicate fields encountered. |

**Body parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `body` | [`StorageState`](/docs/rest_api/storage_apis/storagestate-migration-k8s-io-v1alpha1#storagestate-migration-k8s-io-v1alpha1) schema |  |

**HTTP responses**

| HTTP code | Reponse body |
| --- | --- |
| 200 - OK | [`StorageState`](/docs/rest_api/storage_apis/storagestate-migration-k8s-io-v1alpha1#storagestate-migration-k8s-io-v1alpha1) schema |
| 201 - Created | [`StorageState`](/docs/rest_api/storage_apis/storagestate-migration-k8s-io-v1alpha1#storagestate-migration-k8s-io-v1alpha1) schema |
| 401 - Unauthorized | Empty |

### /apis/migration.k8s.io/v1alpha1/storagestates/&#123;name&#125;/status {#_apismigration_k8s_iov1alpha1storagestatesnamestatus}

**Global path parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `name` | `string` | name of the StorageState |

HTTP method
: ```
  `GET`
  ```

Description
: ```
  read status of the specified StorageState
  ```

**HTTP responses**

| HTTP code | Reponse body |
| --- | --- |
| 200 - OK | [`StorageState`](/docs/rest_api/storage_apis/storagestate-migration-k8s-io-v1alpha1#storagestate-migration-k8s-io-v1alpha1) schema |
| 401 - Unauthorized | Empty |

HTTP method
: ```
  `PATCH`
  ```

Description
: ```
  partially update status of the specified StorageState
  ```

**Query parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `dryRun` | `string` | When present, indicates that modifications should not be persisted. An invalid or unrecognized dryRun directive will result in an error response and no further processing of the request. Valid values are: - All: all dry run stages will be processed |
| `fieldValidation` | `string` | fieldValidation instructs the server on how to handle objects in the request (POST/PUT/PATCH) containing unknown or duplicate fields. Valid values are: - Ignore: This will ignore any unknown fields that are silently dropped from the object, and will ignore all but the last duplicate field that the decoder encounters. This is the default behavior prior to v1.23. - Warn: This will send a warning via the standard warning response header for each unknown field that is dropped from the object, and for each duplicate field that is encountered. The request will still succeed if there are no other errors, and will only persist the last of any duplicate fields. This is the default in v1.23+ - Strict: This will fail the request with a BadRequest error if any unknown fields would be dropped from the object, or if any duplicate fields are present. The error returned from the server will contain all unknown and duplicate fields encountered. |

**HTTP responses**

| HTTP code | Reponse body |
| --- | --- |
| 200 - OK | [`StorageState`](/docs/rest_api/storage_apis/storagestate-migration-k8s-io-v1alpha1#storagestate-migration-k8s-io-v1alpha1) schema |
| 401 - Unauthorized | Empty |

HTTP method
: ```
  `PUT`
  ```

Description
: ```
  replace status of the specified StorageState
  ```

**Query parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `dryRun` | `string` | When present, indicates that modifications should not be persisted. An invalid or unrecognized dryRun directive will result in an error response and no further processing of the request. Valid values are: - All: all dry run stages will be processed |
| `fieldValidation` | `string` | fieldValidation instructs the server on how to handle objects in the request (POST/PUT/PATCH) containing unknown or duplicate fields. Valid values are: - Ignore: This will ignore any unknown fields that are silently dropped from the object, and will ignore all but the last duplicate field that the decoder encounters. This is the default behavior prior to v1.23. - Warn: This will send a warning via the standard warning response header for each unknown field that is dropped from the object, and for each duplicate field that is encountered. The request will still succeed if there are no other errors, and will only persist the last of any duplicate fields. This is the default in v1.23+ - Strict: This will fail the request with a BadRequest error if any unknown fields would be dropped from the object, or if any duplicate fields are present. The error returned from the server will contain all unknown and duplicate fields encountered. |

**Body parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `body` | [`StorageState`](/docs/rest_api/storage_apis/storagestate-migration-k8s-io-v1alpha1#storagestate-migration-k8s-io-v1alpha1) schema |  |

**HTTP responses**

| HTTP code | Reponse body |
| --- | --- |
| 200 - OK | [`StorageState`](/docs/rest_api/storage_apis/storagestate-migration-k8s-io-v1alpha1#storagestate-migration-k8s-io-v1alpha1) schema |
| 201 - Created | [`StorageState`](/docs/rest_api/storage_apis/storagestate-migration-k8s-io-v1alpha1#storagestate-migration-k8s-io-v1alpha1) schema |
| 401 - Unauthorized | Empty |
