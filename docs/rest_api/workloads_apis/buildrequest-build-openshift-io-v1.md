---
title: "BuildRequest [build.openshift.io/v1]"
sidebar_position: 5
---

# BuildRequest \[build.openshift.io/v1\] {#buildrequest-build-openshift-io-v1}

<a id="buildrequest-build-openshift-io-v1"></a>

Description
: BuildRequest is the resource used to pass parameters to build generator

  Compatibility level 1: Stable within a major release for a minimum of 12 months or 3 minor releases (whichever is longer).

Type
: ```
  `object`
  ```

## Specification {#_specification}

| Property | Type | Description |
| --- | --- | --- |
| `apiVersion` | `string` | APIVersion defines the versioned schema of this representation of an object. Servers should convert recognized schemas to the latest internal value, and may reject unrecognized values. More info: https://git.k8s.io/community/contributors/devel/sig-architecture/api-conventions.md#resources |
| `binary` | `object` | BinaryBuildSource describes a binary file to be used for the Docker and Source build strategies, where the file will be extracted and used as the build source. |
| `dockerStrategyOptions` | `object` | DockerStrategyOptions contains extra strategy options for container image builds |
| `env` | [`array (EnvVar)`](/docs/rest_api/objects#io-k8s-api-core-v1-EnvVar) | env contains additional environment variables you want to pass into a builder container. |
| `from` | [`ObjectReference`](/docs/rest_api/objects#io-k8s-api-core-v1-ObjectReference) | from is the reference to the ImageStreamTag that triggered the build. |
| `kind` | `string` | Kind is a string value representing the REST resource this object represents. Servers may infer this from the endpoint the client submits requests to. Cannot be updated. In CamelCase. More info: https://git.k8s.io/community/contributors/devel/sig-architecture/api-conventions.md#types-kinds |
| `lastVersion` | `integer` | lastVersion (optional) is the LastVersion of the BuildConfig that was used to generate the build. If the BuildConfig in the generator doesn’t match, a build will not be generated. |
| `metadata` | [`ObjectMeta`](/docs/rest_api/objects#io-k8s-apimachinery-pkg-apis-meta-v1-ObjectMeta) | metadata is the standard object’s metadata. More info: https://git.k8s.io/community/contributors/devel/sig-architecture/api-conventions.md#metadata |
| `revision` | `object` | SourceRevision is the revision or commit information from the source for the build |
| `sourceStrategyOptions` | `object` | SourceStrategyOptions contains extra strategy options for Source builds |
| `triggeredBy` | `array` | triggeredBy describes which triggers started the most recent update to the build configuration and contains information about those triggers. |
| `triggeredBy[]` | `object` | BuildTriggerCause holds information about a triggered build. It is used for displaying build trigger data for each build and build configuration in oc describe. It is also used to describe which triggers led to the most recent update in the build configuration. |
| `triggeredByImage` | [`ObjectReference`](/docs/rest_api/objects#io-k8s-api-core-v1-ObjectReference) | triggeredByImage is the Image that triggered this build. |

### .binary {#_binary}

Description
: BinaryBuildSource describes a binary file to be used for the Docker and Source build strategies, where the file will be extracted and used as the build source.

Type
: ```
  `object`
  ```

| Property | Type | Description |
| --- | --- | --- |
| `asFile` | `string` | asFile indicates that the provided binary input should be considered a single file within the build input. For example, specifying "webapp.war" would place the provided binary as `/webapp.war` for the builder. If left empty, the Docker and Source build strategies assume this file is a zip, tar, or tar.gz file and extract it as the source. The custom strategy receives this binary as standard input. This filename may not contain slashes or be '..' or '.'. |

### .dockerStrategyOptions {#_dockerstrategyoptions}

Description
: DockerStrategyOptions contains extra strategy options for container image builds

Type
: ```
  `object`
  ```

| Property | Type | Description |
| --- | --- | --- |
| `buildArgs` | [`array (EnvVar)`](/docs/rest_api/objects#io-k8s-api-core-v1-EnvVar) | Args contains any build arguments that are to be passed to Docker.  See https://docs.docker.com/engine/reference/builder/#/arg for more details |
| `noCache` | `boolean` | noCache overrides the docker-strategy noCache option in the build config |

### .revision {#_revision}

Description
: SourceRevision is the revision or commit information from the source for the build

Type
: ```
  `object`
  ```

Required
: - `type`

| Property | Type | Description |
| --- | --- | --- |
| `git` | `object` | GitSourceRevision is the commit information from a git source for a build |
| `type` | `string` | type of the build source, may be one of 'Source', 'Dockerfile', 'Binary', or 'Images' |

### .revision.git {#_revision_git}

Description
: GitSourceRevision is the commit information from a git source for a build

Type
: ```
  `object`
  ```

| Property | Type | Description |
| --- | --- | --- |
| `author` | `object` | SourceControlUser defines the identity of a user of source control |
| `commit` | `string` | commit is the commit hash identifying a specific commit |
| `committer` | `object` | SourceControlUser defines the identity of a user of source control |
| `message` | `string` | message is the description of a specific commit |

### .revision.git.author {#_revision_git_author}

Description
: SourceControlUser defines the identity of a user of source control

Type
: ```
  `object`
  ```

| Property | Type | Description |
| --- | --- | --- |
| `email` | `string` | email of the source control user |
| `name` | `string` | name of the source control user |

### .revision.git.committer {#_revision_git_committer}

Description
: SourceControlUser defines the identity of a user of source control

Type
: ```
  `object`
  ```

| Property | Type | Description |
| --- | --- | --- |
| `email` | `string` | email of the source control user |
| `name` | `string` | name of the source control user |

### .sourceStrategyOptions {#_sourcestrategyoptions}

Description
: SourceStrategyOptions contains extra strategy options for Source builds

Type
: ```
  `object`
  ```

| Property | Type | Description |
| --- | --- | --- |
| `incremental` | `boolean` | incremental overrides the source-strategy incremental option in the build config |

### .triggeredBy {#_triggeredby}

Description
: triggeredBy describes which triggers started the most recent update to the build configuration and contains information about those triggers.

Type
: ```
  `array`
  ```

### .triggeredBy\[\] {#_triggeredby_2}

Description
: BuildTriggerCause holds information about a triggered build. It is used for displaying build trigger data for each build and build configuration in oc describe. It is also used to describe which triggers led to the most recent update in the build configuration.

Type
: ```
  `object`
  ```

| Property | Type | Description |
| --- | --- | --- |
| `bitbucketWebHook` | `object` | BitbucketWebHookCause has information about a Bitbucket webhook that triggered a build. |
| `genericWebHook` | `object` | GenericWebHookCause holds information about a generic WebHook that triggered a build. |
| `githubWebHook` | `object` | GitHubWebHookCause has information about a GitHub webhook that triggered a build. |
| `gitlabWebHook` | `object` | GitLabWebHookCause has information about a GitLab webhook that triggered a build. |
| `imageChangeBuild` | `object` | ImageChangeCause contains information about the image that triggered a build |
| `message` | `string` | message is used to store a human readable message for why the build was triggered. E.g.: "Manually triggered by user", "Configuration change",etc. |

### .triggeredBy\[\].bitbucketWebHook {#_triggeredby_bitbucketwebhook}

Description
: BitbucketWebHookCause has information about a Bitbucket webhook that triggered a build.

Type
: ```
  `object`
  ```

| Property | Type | Description |
| --- | --- | --- |
| `revision` | `object` | SourceRevision is the revision or commit information from the source for the build |
| `secret` | `string` | secret is the obfuscated webhook secret that triggered a build. |

### .triggeredBy\[\].bitbucketWebHook.revision {#_triggeredby_bitbucketwebhook_revision}

Description
: SourceRevision is the revision or commit information from the source for the build

Type
: ```
  `object`
  ```

Required
: - `type`

| Property | Type | Description |
| --- | --- | --- |
| `git` | `object` | GitSourceRevision is the commit information from a git source for a build |
| `type` | `string` | type of the build source, may be one of 'Source', 'Dockerfile', 'Binary', or 'Images' |

### .triggeredBy\[\].bitbucketWebHook.revision.git {#_triggeredby_bitbucketwebhook_revision_git}

Description
: GitSourceRevision is the commit information from a git source for a build

Type
: ```
  `object`
  ```

| Property | Type | Description |
| --- | --- | --- |
| `author` | `object` | SourceControlUser defines the identity of a user of source control |
| `commit` | `string` | commit is the commit hash identifying a specific commit |
| `committer` | `object` | SourceControlUser defines the identity of a user of source control |
| `message` | `string` | message is the description of a specific commit |

### .triggeredBy\[\].bitbucketWebHook.revision.git.author {#_triggeredby_bitbucketwebhook_revision_git_author}

Description
: SourceControlUser defines the identity of a user of source control

Type
: ```
  `object`
  ```

| Property | Type | Description |
| --- | --- | --- |
| `email` | `string` | email of the source control user |
| `name` | `string` | name of the source control user |

### .triggeredBy\[\].bitbucketWebHook.revision.git.committer {#_triggeredby_bitbucketwebhook_revision_git_committer}

Description
: SourceControlUser defines the identity of a user of source control

Type
: ```
  `object`
  ```

| Property | Type | Description |
| --- | --- | --- |
| `email` | `string` | email of the source control user |
| `name` | `string` | name of the source control user |

### .triggeredBy\[\].genericWebHook {#_triggeredby_genericwebhook}

Description
: GenericWebHookCause holds information about a generic WebHook that triggered a build.

Type
: ```
  `object`
  ```

| Property | Type | Description |
| --- | --- | --- |
| `revision` | `object` | SourceRevision is the revision or commit information from the source for the build |
| `secret` | `string` | secret is the obfuscated webhook secret that triggered a build. |

### .triggeredBy\[\].genericWebHook.revision {#_triggeredby_genericwebhook_revision}

Description
: SourceRevision is the revision or commit information from the source for the build

Type
: ```
  `object`
  ```

Required
: - `type`

| Property | Type | Description |
| --- | --- | --- |
| `git` | `object` | GitSourceRevision is the commit information from a git source for a build |
| `type` | `string` | type of the build source, may be one of 'Source', 'Dockerfile', 'Binary', or 'Images' |

### .triggeredBy\[\].genericWebHook.revision.git {#_triggeredby_genericwebhook_revision_git}

Description
: GitSourceRevision is the commit information from a git source for a build

Type
: ```
  `object`
  ```

| Property | Type | Description |
| --- | --- | --- |
| `author` | `object` | SourceControlUser defines the identity of a user of source control |
| `commit` | `string` | commit is the commit hash identifying a specific commit |
| `committer` | `object` | SourceControlUser defines the identity of a user of source control |
| `message` | `string` | message is the description of a specific commit |

### .triggeredBy\[\].genericWebHook.revision.git.author {#_triggeredby_genericwebhook_revision_git_author}

Description
: SourceControlUser defines the identity of a user of source control

Type
: ```
  `object`
  ```

| Property | Type | Description |
| --- | --- | --- |
| `email` | `string` | email of the source control user |
| `name` | `string` | name of the source control user |

### .triggeredBy\[\].genericWebHook.revision.git.committer {#_triggeredby_genericwebhook_revision_git_committer}

Description
: SourceControlUser defines the identity of a user of source control

Type
: ```
  `object`
  ```

| Property | Type | Description |
| --- | --- | --- |
| `email` | `string` | email of the source control user |
| `name` | `string` | name of the source control user |

### .triggeredBy\[\].githubWebHook {#_triggeredby_githubwebhook}

Description
: GitHubWebHookCause has information about a GitHub webhook that triggered a build.

Type
: ```
  `object`
  ```

| Property | Type | Description |
| --- | --- | --- |
| `revision` | `object` | SourceRevision is the revision or commit information from the source for the build |
| `secret` | `string` | secret is the obfuscated webhook secret that triggered a build. |

### .triggeredBy\[\].githubWebHook.revision {#_triggeredby_githubwebhook_revision}

Description
: SourceRevision is the revision or commit information from the source for the build

Type
: ```
  `object`
  ```

Required
: - `type`

| Property | Type | Description |
| --- | --- | --- |
| `git` | `object` | GitSourceRevision is the commit information from a git source for a build |
| `type` | `string` | type of the build source, may be one of 'Source', 'Dockerfile', 'Binary', or 'Images' |

### .triggeredBy\[\].githubWebHook.revision.git {#_triggeredby_githubwebhook_revision_git}

Description
: GitSourceRevision is the commit information from a git source for a build

Type
: ```
  `object`
  ```

| Property | Type | Description |
| --- | --- | --- |
| `author` | `object` | SourceControlUser defines the identity of a user of source control |
| `commit` | `string` | commit is the commit hash identifying a specific commit |
| `committer` | `object` | SourceControlUser defines the identity of a user of source control |
| `message` | `string` | message is the description of a specific commit |

### .triggeredBy\[\].githubWebHook.revision.git.author {#_triggeredby_githubwebhook_revision_git_author}

Description
: SourceControlUser defines the identity of a user of source control

Type
: ```
  `object`
  ```

| Property | Type | Description |
| --- | --- | --- |
| `email` | `string` | email of the source control user |
| `name` | `string` | name of the source control user |

### .triggeredBy\[\].githubWebHook.revision.git.committer {#_triggeredby_githubwebhook_revision_git_committer}

Description
: SourceControlUser defines the identity of a user of source control

Type
: ```
  `object`
  ```

| Property | Type | Description |
| --- | --- | --- |
| `email` | `string` | email of the source control user |
| `name` | `string` | name of the source control user |

### .triggeredBy\[\].gitlabWebHook {#_triggeredby_gitlabwebhook}

Description
: GitLabWebHookCause has information about a GitLab webhook that triggered a build.

Type
: ```
  `object`
  ```

| Property | Type | Description |
| --- | --- | --- |
| `revision` | `object` | SourceRevision is the revision or commit information from the source for the build |
| `secret` | `string` | secret is the obfuscated webhook secret that triggered a build. |

### .triggeredBy\[\].gitlabWebHook.revision {#_triggeredby_gitlabwebhook_revision}

Description
: SourceRevision is the revision or commit information from the source for the build

Type
: ```
  `object`
  ```

Required
: - `type`

| Property | Type | Description |
| --- | --- | --- |
| `git` | `object` | GitSourceRevision is the commit information from a git source for a build |
| `type` | `string` | type of the build source, may be one of 'Source', 'Dockerfile', 'Binary', or 'Images' |

### .triggeredBy\[\].gitlabWebHook.revision.git {#_triggeredby_gitlabwebhook_revision_git}

Description
: GitSourceRevision is the commit information from a git source for a build

Type
: ```
  `object`
  ```

| Property | Type | Description |
| --- | --- | --- |
| `author` | `object` | SourceControlUser defines the identity of a user of source control |
| `commit` | `string` | commit is the commit hash identifying a specific commit |
| `committer` | `object` | SourceControlUser defines the identity of a user of source control |
| `message` | `string` | message is the description of a specific commit |

### .triggeredBy\[\].gitlabWebHook.revision.git.author {#_triggeredby_gitlabwebhook_revision_git_author}

Description
: SourceControlUser defines the identity of a user of source control

Type
: ```
  `object`
  ```

| Property | Type | Description |
| --- | --- | --- |
| `email` | `string` | email of the source control user |
| `name` | `string` | name of the source control user |

### .triggeredBy\[\].gitlabWebHook.revision.git.committer {#_triggeredby_gitlabwebhook_revision_git_committer}

Description
: SourceControlUser defines the identity of a user of source control

Type
: ```
  `object`
  ```

| Property | Type | Description |
| --- | --- | --- |
| `email` | `string` | email of the source control user |
| `name` | `string` | name of the source control user |

### .triggeredBy\[\].imageChangeBuild {#_triggeredby_imagechangebuild}

Description
: ImageChangeCause contains information about the image that triggered a build

Type
: ```
  `object`
  ```

| Property | Type | Description |
| --- | --- | --- |
| `fromRef` | [`ObjectReference`](/docs/rest_api/objects#io-k8s-api-core-v1-ObjectReference) | fromRef contains detailed information about an image that triggered a build. |
| `imageID` | `string` | imageID is the ID of the image that triggered a new build. |

## API endpoints {#_api_endpoints}

The following API endpoints are available:

- `/apis/build.openshift.io/v1/namespaces/{namespace}/builds/{name}/clone`
  - `POST`: create clone of a Build
- `/apis/build.openshift.io/v1/namespaces/{namespace}/buildconfigs/{name}/instantiate`
  - `POST`: create instantiate of a BuildConfig

### /apis/build.openshift.io/v1/namespaces/&#123;namespace&#125;/builds/&#123;name&#125;/clone {#_apisbuild_openshift_iov1namespacesnamespacebuildsnameclone}

**Global path parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `name` | `string` | name of the BuildRequest |

**Global query parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `dryRun` | `string` | When present, indicates that modifications should not be persisted. An invalid or unrecognized dryRun directive will result in an error response and no further processing of the request. Valid values are: - All: all dry run stages will be processed |
| `fieldValidation` | `string` | fieldValidation instructs the server on how to handle objects in the request (POST/PUT/PATCH) containing unknown or duplicate fields. Valid values are: - Ignore: This will ignore any unknown fields that are silently dropped from the object, and will ignore all but the last duplicate field that the decoder encounters. This is the default behavior prior to v1.23. - Warn: This will send a warning via the standard warning response header for each unknown field that is dropped from the object, and for each duplicate field that is encountered. The request will still succeed if there are no other errors, and will only persist the last of any duplicate fields. This is the default in v1.23+ - Strict: This will fail the request with a BadRequest error if any unknown fields would be dropped from the object, or if any duplicate fields are present. The error returned from the server will contain all unknown and duplicate fields encountered. |

HTTP method
: ```
  `POST`
  ```

Description
: ```
  create clone of a Build
  ```

**Body parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `body` | [`BuildRequest`](/docs/rest_api/workloads_apis/buildrequest-build-openshift-io-v1#buildrequest-build-openshift-io-v1) schema |  |

**HTTP responses**

| HTTP code | Reponse body |
| --- | --- |
| 200 - OK | [`BuildRequest`](/docs/rest_api/workloads_apis/buildrequest-build-openshift-io-v1#buildrequest-build-openshift-io-v1) schema |
| 201 - Created | [`BuildRequest`](/docs/rest_api/workloads_apis/buildrequest-build-openshift-io-v1#buildrequest-build-openshift-io-v1) schema |
| 202 - Accepted | [`BuildRequest`](/docs/rest_api/workloads_apis/buildrequest-build-openshift-io-v1#buildrequest-build-openshift-io-v1) schema |
| 401 - Unauthorized | Empty |

### /apis/build.openshift.io/v1/namespaces/&#123;namespace&#125;/buildconfigs/&#123;name&#125;/instantiate {#_apisbuild_openshift_iov1namespacesnamespacebuildconfigsnameinstantiate}

**Global path parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `name` | `string` | name of the BuildRequest |

**Global query parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `dryRun` | `string` | When present, indicates that modifications should not be persisted. An invalid or unrecognized dryRun directive will result in an error response and no further processing of the request. Valid values are: - All: all dry run stages will be processed |
| `fieldValidation` | `string` | fieldValidation instructs the server on how to handle objects in the request (POST/PUT/PATCH) containing unknown or duplicate fields. Valid values are: - Ignore: This will ignore any unknown fields that are silently dropped from the object, and will ignore all but the last duplicate field that the decoder encounters. This is the default behavior prior to v1.23. - Warn: This will send a warning via the standard warning response header for each unknown field that is dropped from the object, and for each duplicate field that is encountered. The request will still succeed if there are no other errors, and will only persist the last of any duplicate fields. This is the default in v1.23+ - Strict: This will fail the request with a BadRequest error if any unknown fields would be dropped from the object, or if any duplicate fields are present. The error returned from the server will contain all unknown and duplicate fields encountered. |

HTTP method
: ```
  `POST`
  ```

Description
: ```
  create instantiate of a BuildConfig
  ```

**Body parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `body` | [`BuildRequest`](/docs/rest_api/workloads_apis/buildrequest-build-openshift-io-v1#buildrequest-build-openshift-io-v1) schema |  |

**HTTP responses**

| HTTP code | Reponse body |
| --- | --- |
| 200 - OK | [`Build`](/docs/rest_api/workloads_apis/build-build-openshift-io-v1#build-build-openshift-io-v1) schema |
| 201 - Created | [`Build`](/docs/rest_api/workloads_apis/build-build-openshift-io-v1#build-build-openshift-io-v1) schema |
| 202 - Accepted | [`Build`](/docs/rest_api/workloads_apis/build-build-openshift-io-v1#build-build-openshift-io-v1) schema |
| 401 - Unauthorized | Empty |
