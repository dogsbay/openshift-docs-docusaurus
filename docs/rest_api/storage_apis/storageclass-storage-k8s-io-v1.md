---
title: "StorageClass [storage.k8s.io/v1]"
sidebar_position: 7
---

# StorageClass \[storage.k8s.io/v1\] {#storageclass-storage-k8s-io-v1}

<a id="storageclass-storage-k8s-io-v1"></a>

Description
: StorageClass describes the parameters for a class of storage for which PersistentVolumes can be dynamically provisioned.

  StorageClasses are non-namespaced; the name of the storage class according to etcd is in ObjectMeta.Name.

Type
: ```
  `object`
  ```

Required
: - `provisioner`

## Specification {#_specification}

| Property | Type | Description |
| --- | --- | --- |
| `allowVolumeExpansion` | `boolean` | allowVolumeExpansion shows whether the storage class allow volume expand. |
| `allowedTopologies` | [`array (TopologySelectorTerm)`](/docs/rest_api/objects#io-k8s-api-core-v1-TopologySelectorTerm) | allowedTopologies restrict the node topologies where volumes can be dynamically provisioned. Each volume plugin defines its own supported topology specifications. An empty TopologySelectorTerm list means there is no topology restriction. This field is only honored by servers that enable the VolumeScheduling feature. |
| `apiVersion` | `string` | APIVersion defines the versioned schema of this representation of an object. Servers should convert recognized schemas to the latest internal value, and may reject unrecognized values. More info: https://git.k8s.io/community/contributors/devel/sig-architecture/api-conventions.md#resources |
| `kind` | `string` | Kind is a string value representing the REST resource this object represents. Servers may infer this from the endpoint the client submits requests to. Cannot be updated. In CamelCase. More info: https://git.k8s.io/community/contributors/devel/sig-architecture/api-conventions.md#types-kinds |
| `metadata` | [`ObjectMeta`](/docs/rest_api/objects#io-k8s-apimachinery-pkg-apis-meta-v1-ObjectMeta) | Standard object’s metadata. More info: https://git.k8s.io/community/contributors/devel/sig-architecture/api-conventions.md#metadata |
| `mountOptions` | `array (string)` | mountOptions controls the mountOptions for dynamically provisioned PersistentVolumes of this storage class. e.g. \["ro", "soft"\]. Not validated - mount of the PVs will simply fail if one is invalid. |
| `parameters` | `object (string)` | parameters holds the parameters for the provisioner that should create volumes of this storage class. |
| `provisioner` | `string` | provisioner indicates the type of the provisioner. |
| `reclaimPolicy` | `string` | reclaimPolicy controls the reclaimPolicy for dynamically provisioned PersistentVolumes of this storage class. Defaults to Delete.<br>Possible enum values:  - `"Delete"` means the volume will be deleted from Kubernetes on release from its claim. The volume plugin must support Deletion.  - `"Recycle"` means the volume will be recycled back into the pool of unbound persistent volumes on release from its claim. The volume plugin must support Recycling.  - `"Retain"` means the volume will be left in its current phase (Released) for manual reclamation by the administrator. The default policy is Retain. |
| `volumeBindingMode` | `string` | volumeBindingMode indicates how PersistentVolumeClaims should be provisioned and bound.  When unset, VolumeBindingImmediate is used. This field is only honored by servers that enable the VolumeScheduling feature.<br>Possible enum values:  - `"Immediate"` indicates that PersistentVolumeClaims should be immediately provisioned and bound. This is the default mode.  - `"WaitForFirstConsumer"` indicates that PersistentVolumeClaims should not be provisioned and bound until the first Pod is created that references the PeristentVolumeClaim. The volume provisioning and binding will occur during Pod scheduing. |

## API endpoints {#_api_endpoints}

The following API endpoints are available:

- `/apis/storage.k8s.io/v1/storageclasses`
  - `DELETE`: delete collection of StorageClass
  - `GET`: list or watch objects of kind StorageClass
  - `POST`: create a StorageClass
- `/apis/storage.k8s.io/v1/watch/storageclasses`
  - `GET`: watch individual changes to a list of StorageClass. deprecated: use the 'watch' parameter with a list operation instead.
- `/apis/storage.k8s.io/v1/storageclasses/{name}`
  - `DELETE`: delete a StorageClass
  - `GET`: read the specified StorageClass
  - `PATCH`: partially update the specified StorageClass
  - `PUT`: replace the specified StorageClass
- `/apis/storage.k8s.io/v1/watch/storageclasses/{name}`
  - `GET`: watch changes to an object of kind StorageClass. deprecated: use the 'watch' parameter with a list operation instead, filtered to a single item with the 'fieldSelector' parameter.

### /apis/storage.k8s.io/v1/storageclasses {#_apisstorage_k8s_iov1storageclasses}

HTTP method
: ```
  `DELETE`
  ```

Description
: ```
  delete collection of StorageClass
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
  list or watch objects of kind StorageClass
  ```

**HTTP responses**

| HTTP code | Reponse body |
| --- | --- |
| 200 - OK | [`StorageClassList`](/docs/rest_api/objects#io-k8s-api-storage-v1-StorageClassList) schema |
| 401 - Unauthorized | Empty |

HTTP method
: ```
  `POST`
  ```

Description
: ```
  create a StorageClass
  ```

**Query parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `dryRun` | `string` | When present, indicates that modifications should not be persisted. An invalid or unrecognized dryRun directive will result in an error response and no further processing of the request. Valid values are: - All: all dry run stages will be processed |
| `fieldValidation` | `string` | fieldValidation instructs the server on how to handle objects in the request (POST/PUT/PATCH) containing unknown or duplicate fields. Valid values are: - Ignore: This will ignore any unknown fields that are silently dropped from the object, and will ignore all but the last duplicate field that the decoder encounters. This is the default behavior prior to v1.23. - Warn: This will send a warning via the standard warning response header for each unknown field that is dropped from the object, and for each duplicate field that is encountered. The request will still succeed if there are no other errors, and will only persist the last of any duplicate fields. This is the default in v1.23+ - Strict: This will fail the request with a BadRequest error if any unknown fields would be dropped from the object, or if any duplicate fields are present. The error returned from the server will contain all unknown and duplicate fields encountered. |

**Body parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `body` | [`StorageClass`](/docs/rest_api/storage_apis/storageclass-storage-k8s-io-v1#storageclass-storage-k8s-io-v1) schema |  |

**HTTP responses**

| HTTP code | Reponse body |
| --- | --- |
| 200 - OK | [`StorageClass`](/docs/rest_api/storage_apis/storageclass-storage-k8s-io-v1#storageclass-storage-k8s-io-v1) schema |
| 201 - Created | [`StorageClass`](/docs/rest_api/storage_apis/storageclass-storage-k8s-io-v1#storageclass-storage-k8s-io-v1) schema |
| 202 - Accepted | [`StorageClass`](/docs/rest_api/storage_apis/storageclass-storage-k8s-io-v1#storageclass-storage-k8s-io-v1) schema |
| 401 - Unauthorized | Empty |

### /apis/storage.k8s.io/v1/watch/storageclasses {#_apisstorage_k8s_iov1watchstorageclasses}

HTTP method
: ```
  `GET`
  ```

Description
: ```
  watch individual changes to a list of StorageClass. deprecated: use the &#x27;watch&#x27; parameter with a list operation instead.
  ```

**HTTP responses**

| HTTP code | Reponse body |
| --- | --- |
| 200 - OK | [`WatchEvent`](/docs/rest_api/objects#io-k8s-apimachinery-pkg-apis-meta-v1-WatchEvent) schema |
| 401 - Unauthorized | Empty |

### /apis/storage.k8s.io/v1/storageclasses/&#123;name&#125; {#_apisstorage_k8s_iov1storageclassesname}

**Global path parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `name` | `string` | name of the StorageClass |

HTTP method
: ```
  `DELETE`
  ```

Description
: ```
  delete a StorageClass
  ```

**Query parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `dryRun` | `string` | When present, indicates that modifications should not be persisted. An invalid or unrecognized dryRun directive will result in an error response and no further processing of the request. Valid values are: - All: all dry run stages will be processed |

**HTTP responses**

| HTTP code | Reponse body |
| --- | --- |
| 200 - OK | [`StorageClass`](/docs/rest_api/storage_apis/storageclass-storage-k8s-io-v1#storageclass-storage-k8s-io-v1) schema |
| 202 - Accepted | [`StorageClass`](/docs/rest_api/storage_apis/storageclass-storage-k8s-io-v1#storageclass-storage-k8s-io-v1) schema |
| 401 - Unauthorized | Empty |

HTTP method
: ```
  `GET`
  ```

Description
: ```
  read the specified StorageClass
  ```

**HTTP responses**

| HTTP code | Reponse body |
| --- | --- |
| 200 - OK | [`StorageClass`](/docs/rest_api/storage_apis/storageclass-storage-k8s-io-v1#storageclass-storage-k8s-io-v1) schema |
| 401 - Unauthorized | Empty |

HTTP method
: ```
  `PATCH`
  ```

Description
: ```
  partially update the specified StorageClass
  ```

**Query parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `dryRun` | `string` | When present, indicates that modifications should not be persisted. An invalid or unrecognized dryRun directive will result in an error response and no further processing of the request. Valid values are: - All: all dry run stages will be processed |
| `fieldValidation` | `string` | fieldValidation instructs the server on how to handle objects in the request (POST/PUT/PATCH) containing unknown or duplicate fields. Valid values are: - Ignore: This will ignore any unknown fields that are silently dropped from the object, and will ignore all but the last duplicate field that the decoder encounters. This is the default behavior prior to v1.23. - Warn: This will send a warning via the standard warning response header for each unknown field that is dropped from the object, and for each duplicate field that is encountered. The request will still succeed if there are no other errors, and will only persist the last of any duplicate fields. This is the default in v1.23+ - Strict: This will fail the request with a BadRequest error if any unknown fields would be dropped from the object, or if any duplicate fields are present. The error returned from the server will contain all unknown and duplicate fields encountered. |

**HTTP responses**

| HTTP code | Reponse body |
| --- | --- |
| 200 - OK | [`StorageClass`](/docs/rest_api/storage_apis/storageclass-storage-k8s-io-v1#storageclass-storage-k8s-io-v1) schema |
| 201 - Created | [`StorageClass`](/docs/rest_api/storage_apis/storageclass-storage-k8s-io-v1#storageclass-storage-k8s-io-v1) schema |
| 401 - Unauthorized | Empty |

HTTP method
: ```
  `PUT`
  ```

Description
: ```
  replace the specified StorageClass
  ```

**Query parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `dryRun` | `string` | When present, indicates that modifications should not be persisted. An invalid or unrecognized dryRun directive will result in an error response and no further processing of the request. Valid values are: - All: all dry run stages will be processed |
| `fieldValidation` | `string` | fieldValidation instructs the server on how to handle objects in the request (POST/PUT/PATCH) containing unknown or duplicate fields. Valid values are: - Ignore: This will ignore any unknown fields that are silently dropped from the object, and will ignore all but the last duplicate field that the decoder encounters. This is the default behavior prior to v1.23. - Warn: This will send a warning via the standard warning response header for each unknown field that is dropped from the object, and for each duplicate field that is encountered. The request will still succeed if there are no other errors, and will only persist the last of any duplicate fields. This is the default in v1.23+ - Strict: This will fail the request with a BadRequest error if any unknown fields would be dropped from the object, or if any duplicate fields are present. The error returned from the server will contain all unknown and duplicate fields encountered. |

**Body parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `body` | [`StorageClass`](/docs/rest_api/storage_apis/storageclass-storage-k8s-io-v1#storageclass-storage-k8s-io-v1) schema |  |

**HTTP responses**

| HTTP code | Reponse body |
| --- | --- |
| 200 - OK | [`StorageClass`](/docs/rest_api/storage_apis/storageclass-storage-k8s-io-v1#storageclass-storage-k8s-io-v1) schema |
| 201 - Created | [`StorageClass`](/docs/rest_api/storage_apis/storageclass-storage-k8s-io-v1#storageclass-storage-k8s-io-v1) schema |
| 401 - Unauthorized | Empty |

### /apis/storage.k8s.io/v1/watch/storageclasses/&#123;name&#125; {#_apisstorage_k8s_iov1watchstorageclassesname}

**Global path parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `name` | `string` | name of the StorageClass |

HTTP method
: ```
  `GET`
  ```

Description
: ```
  watch changes to an object of kind StorageClass. deprecated: use the &#x27;watch&#x27; parameter with a list operation instead, filtered to a single item with the &#x27;fieldSelector&#x27; parameter.
  ```

**HTTP responses**

| HTTP code | Reponse body |
| --- | --- |
| 200 - OK | [`WatchEvent`](/docs/rest_api/objects#io-k8s-apimachinery-pkg-apis-meta-v1-WatchEvent) schema |
| 401 - Unauthorized | Empty |
