# Changelog

## Unreleased version

## 1.16.0

### BREAKING CHANGES

* Use 1.22.0 of OpenTelemetry.Exporter.OpenTelemetryProtocol ([#820](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/820))
  * **Breaking:** `HttpClient` instances created by the exporter directly no
    longer automatically store cookies set by responses from the endpoint or
    send them with later export requests, except in browser environments where
    cookie handling is unchanged. Explicitly configured `Cookie` headers are
    still sent. See [Configure HttpClient](https://github.com/open-telemetry/opentelemetry-dotnet/blob/core-1.22.0/src/OpenTelemetry.Exporter.OpenTelemetryProtocol/README.md#configure-httpclient)
    to prevent `HttpClient` created by `IHttpClientFactory` from using cookies.
    ([#8131](https://github.com/open-telemetry/opentelemetry-dotnet/pull/8131))
  * **Breaking:** `ExportProcessorType.Simple` no longer exports each span or
    log record on the thread which ended it, which could stall an application
    under concurrent load. Each is still exported on its own, in order, as soon
    as it has ended, but by a thread of the processor, so it may not have been
    exported when the call that ended it returns, and at most 2048 are queued
    before further ones are dropped. Call `ForceFlush()` and check its result to
    wait for pending exports. On single-threaded platforms, it triggers export
    without waiting and returns `false` while exports are still pending.
    ([#8134](https://github.com/open-telemetry/opentelemetry-dotnet/pull/8134))
  * **Breaking:** When running on .NET on non-Windows platforms, a directory in
    the path of the experimental disk retry directory which is writable by its
    group or by other users is no longer accepted even if it has the sticky bit
    set (such as `/tmp`), and a directory or symbolic link whose owner cannot be
    determined is no longer accepted. Use a directory which only the
    application's user can write to, or disable the checks by setting
    `OTEL_DOTNET_EXPERIMENTAL_OTLP_DISK_RETRY_CHECK_PERMISSIONS` to `false`.
    ([#8160](https://github.com/open-telemetry/opentelemetry-dotnet/pull/8160))
* Use 1.22.0 of OpenTelemetry.Instrumentation.AWS ([#820](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/820))
  * **Breaking Change**: Failed AWS SDK calls no longer export the exception
    message as the span status description, nor record the exception as an
    `exception` event or the `exception.message` and `exception.stacktrace`
    span attributes by default, as the message returned by an AWS service may
    quote sensitive values from the request. The event and attributes are now
    only recorded when the new `AWSClientInstrumentationOptions.RecordException`
    option is set to `true`.
    ([#5862](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5862))
* Use 1.22.0 of OpenTelemetry.Instrumentation.AWSLambda ([#820](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/820))
  * **Breaking Change** Exception messages are no longer exported as the span
    status description, and `exception` events are no longer recorded by
    default, as they can contain data from the function input. Set the new
    `AWSLambdaInstrumentationOptions.RecordException` option to `true` to record
    `exception` events. The exception type is now recorded in the `error.type`
    attribute.
    ([#5877](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5877))
* Use 1.22.0 of OpenTelemetry.Instrumentation.AspNet ([#820](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/820))
  * **Breaking Change** Use verified controller and action names or configured
    defaults in `http.route` and span names for conventional ASP.NET routes.
    Keep the route tokens when no trusted name is available. Omit `http.route`
    when Web API attribute route candidates have different templates. For 5xx
    responses, use the status code as `error.type` on duration metrics and
    spans with error status when no error type was recorded.
    ([#6231](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/6231))
* Use 1.22.0 of OpenTelemetry.Instrumentation.AspNetCore ([#820](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/820))
  * **Breaking Change**: Update Semantic Conventions for RPC/gRPC to version
    [1.45.0](https://github.com/open-telemetry/semantic-conventions/blob/v1.45.0/docs/rpc/README.md).
    When the experimental gRPC support is on, the `rpc.response.status_code`
    attribute is renamed to `rpc.status_code`.
    ([#6071](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/6071))
  * **Breaking Change**: Fixed missing gRPC attributes on the server span for
    an unimplemented method or service, when gRPC support is on. The span now
    has `rpc.method` set to `_OTHER`, `rpc.method_original` set to the called
    method, the name `grpc` and the status `Error`. For a recognized method,
    `rpc.method_original` preserves the requested name when it differs from the
    registered name.
    ([#6109](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/6109))
* Use 1.22.0-beta.1 of OpenTelemetry.Instrumentation.EntityFrameworkCore ([#820](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/820))
  * **Breaking Change** Redact double-quoted identifiers for SQLite, Firebird,
    Db2, and SQL Server. Ambiguous MySQL/MariaDB and PostgreSQL quoting can
    truncate query text. Omit query details for unknown providers and ambiguous
    SQLite statements. Improve SQLite filename and credential redaction.
    ([#6254](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/6254))
* Use 1.22.0-beta.1 of OpenTelemetry.Instrumentation.GrpcNetClient ([#820](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/820))
  * **Breaking Change**: Update to version
    [1.45.0](https://github.com/open-telemetry/semantic-conventions/blob/v1.45.0/docs/rpc/grpc.md)
    of the Semantic Conventions for gRPC. The `rpc.response.status_code`
    attribute is renamed to `rpc.status_code`.
    ([#6071](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/6071))
* Use 1.22.0 of OpenTelemetry.Instrumentation.SqlClient ([#820](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/820))
  * **Breaking Change** Redact double-quoted identifiers in query text and keep
    bracketed aliases of redacted table names out of query summaries. Improve
    SQL credential redaction.
    ([#6254](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/6254))

### New features

* Use 1.22.0 of OpenTelemetry ([#820](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/820))
  * Added `Sdk.DefaultTextMapPropagator` to expose the SDK's default
    `TextMapPropagator`.
    ([#8129](https://github.com/open-telemetry/opentelemetry-dotnet/pull/8129))
* Use 1.22.0 of OpenTelemetry.Exporter.OpenTelemetryProtocol ([#820](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/820))
  * With experimental retry enabled, the OTLP/HTTP exporter retries
    `408 Request Timeout`. In-memory retry honors `Retry-After` for all
    retryable HTTP status codes.
    ([#8215](https://github.com/open-telemetry/opentelemetry-dotnet/pull/8215))
  * The OTLP/gRPC exporter preserves the gRPC status when a response contains
    duplicate retry metadata. With experimental retry enabled, it uses
    `RetryInfo` from trailers-only responses to determine retry eligibility
    and redacts malformed retry metadata in diagnostic warnings.
    ([#8215](https://github.com/open-telemetry/opentelemetry-dotnet/pull/8215))
  * The experimental disk retry feature now rechecks directory permissions
    before reading, leasing, writing or removing stored requests on .NET 10 and
    later on non-Windows platforms. Leasing or claiming a file checks for an
    existing destination before renaming and skips the copy fallback on
    permission errors.
    ([#8214](https://github.com/open-telemetry/opentelemetry-dotnet/pull/8214))
  * On Linux, the experimental disk retry feature now verifies directory
    ownership on .NET 10 and later when a user namespace can report the same
    user ID for different owners. The check sets the directory's last access
    time to its existing value. If that fails, including on a read-only file
    system, the directory is rejected.
    ([#8214](https://github.com/open-telemetry/opentelemetry-dotnet/pull/8214))
* Use 1.22.0 of OpenTelemetry.Instrumentation.AWS ([#820](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/820))
  * Added the `aws.dynamodb.*` span attributes that the semantic conventions
    defined for DynamoDB operations, such as `aws.dynamodb.limit`.
    `BatchGetItem` and `BatchWriteItem` spans now also set
    `aws.dynamodb.table_names`.
    ([#6140](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/6140))
  * Add the `aws.step_functions.state_machine.arn` and
    `aws.step_functions.activity.arn` attributes to Step Functions spans when
    `SemanticConventionVersion.V1_40_0` or later is used.
    ([#6113](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/6113))
* Use 1.22.0 of OpenTelemetry.Instrumentation.AWSLambda ([#820](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/820))
  * Add the `aws.log.group.names` resource attribute, populated from the
    `AWS_LAMBDA_LOG_GROUP_NAME` environment variable.
    ([#6088](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/6088))
* Use 1.22.0-beta.1 of OpenTelemetry.Instrumentation.Hangfire ([#820](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/820))
  * Added the `workflow.platform.name` attribute with the value `hangfire` to
    job activities.
    ([#6106](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/6106))
* Updated the following packages to versions with no other user-facing changes
  ([#820](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/820)):
  * OpenTelemetry.Extensions.Hosting 1.22.0
  * OpenTelemetry.Instrumentation.Cassandra 1.0.0-beta.14
  * OpenTelemetry.Instrumentation.Process 1.22.0-rc.1
  * OpenTelemetry.Instrumentation.Quartz 1.22.0-beta.1
  * OpenTelemetry.Instrumentation.Runtime 1.22.0
  * OpenTelemetry.Resources.Host 1.22.0-beta.1
  * OpenTelemetry.Resources.OperatingSystem 1.22.0-beta.1
  * OpenTelemetry.Resources.Process 1.22.0-rc.1
  * OpenTelemetry.Resources.ProcessRuntime 1.22.0-beta.1

### Bug Fixes

* Raise the minimum `System.Text.Json` version required by
  `Grafana.OpenTelemetry.Base` on `netstandard2.0` and `net462` from `10.0.0` to
  `10.0.16` to address
  [CVE-2026-128145](https://github.com/advisories/GHSA-jhxf-6qff-p2jg).
  ([#820](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/820))
* Use 1.22.0 of OpenTelemetry ([#820](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/820))
  * Fixed `BatchActivityExportProcessor` and `SimpleActivityExportProcessor`
    counting non-sampled (`RECORD_ONLY`) spans in the experimental
    `otel.sdk.processor.span.processed` metric.
    ([#8206](https://github.com/open-telemetry/opentelemetry-dotnet/pull/8206))
  * Self-diagnostics log entries now indent every line after the first and write
    control characters as `\uXXXX` escapes, so that text in a message can no
    longer start a line that reads as a separate entry.
    ([#8145](https://github.com/open-telemetry/opentelemetry-dotnet/pull/8145))
  * Fixed `ForceFlush` on batch export processors reporting success before
    pending exports had finished.
    ([#8134](https://github.com/open-telemetry/opentelemetry-dotnet/pull/8134))
  * Fixed `PeriodicExportingMetricReader` sometimes collecting twice in quick
    succession when a periodic wait returns early.
    ([#8161](https://github.com/open-telemetry/opentelemetry-dotnet/pull/8161))
  * The self-diagnostics `OTEL_DIAGNOSTICS.json` file being temporarily locked
    by another process is no longer treated as the file having been removed.
    ([#8158](https://github.com/open-telemetry/opentelemetry-dotnet/pull/8158))
  * Improved metric recording resilience to hash collisions between tag values.
    ([#8167](https://github.com/open-telemetry/opentelemetry-dotnet/pull/8167))
  * Fixed the self-diagnostics file sink dropping entries for 30 seconds when
    the name of its next log file was already in use. It now opens a file with a
    different name immediately.
    ([#8159](https://github.com/open-telemetry/opentelemetry-dotnet/pull/8159))
  * Fixed the self-diagnostics file sink counting files it did not create
    towards `MaxRetainedFiles` when their names matched its log file names.
    Log files written while `MaxRetainedFiles` was `0` (unlimited) are no longer
    pruned if a positive limit is configured later.
    ([#8159](https://github.com/open-telemetry/opentelemetry-dotnet/pull/8159))
* Use 1.22.0 of OpenTelemetry.Exporter.OpenTelemetryProtocol ([#820](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/820))
  * Fixed the OTLP/gRPC exporter not exporting again on .NET after a connection
    to the `https` endpoint was made without HTTP/2 being negotiated. The
    `HttpClient` created by the exporter is now replaced when this happens. An
    `HttpClient` supplied through `HttpClientFactory` is not replaced.
    ([#8144](https://github.com/open-telemetry/opentelemetry-dotnet/pull/8144))
  * Fixed a whole batch of log records being dropped when the exception, scopes
    or attributes of one of the log records cannot be read. Only the data which
    could not be read, and any that follows it in the same scope or attribute
    list, is now left out of that log record, and is counted as dropped.
    ([#8143](https://github.com/open-telemetry/opentelemetry-dotnet/pull/8143))
  * Fixed the experimental disk retry feature resending stored requests without
    suppressing instrumentation, so that the exporter's own requests could be
    traced and exported by the application's exporters.
    ([#8164](https://github.com/open-telemetry/opentelemetry-dotnet/pull/8164))
  * Fixed `OtlpMetricExporter` dropping every collection once the metrics did
    not fit in a single request of `OtlpExporterOptions.MaxRequestSizeBytes`,
    which with cumulative temporality stopped the export of all metrics until
    the process was restarted. Such a batch is now sent as several requests,
    each cut at the end of a metric point, and only a metric point which does
    not fit in a request on its own is dropped.
    ([#8132](https://github.com/open-telemetry/opentelemetry-dotnet/pull/8132))
  * Fixed the experimental disk retry feature creating the retry directory and
    its `traces`, `metrics` and `logs` subdirectories with the default
    permissions instead of being accessible to the current user only when
    running on .NET on non-Windows platforms. This could also cause creating the
    exporter to fail when the umask of the process left them writable by other
    users. Directories that already exist are not changed, so those created by
    earlier versions need their permissions restricted manually.
    ([#8162](https://github.com/open-telemetry/opentelemetry-dotnet/pull/8162))
  * Fixed the experimental disk retry feature creating the directories in the
    path of the retry directory before checking the directory they are created
    in when running on .NET on non-Windows platforms. They are now created one
    at a time, once the directory above has passed the checks.
    ([#8162](https://github.com/open-telemetry/opentelemetry-dotnet/pull/8162))
* Use 1.22.0 of OpenTelemetry.Instrumentation.AWS ([#820](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/820))
  * An attribute taken from a request is no longer removed when the response
    omits the same value.
    ([#6113](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/6113))
* Use 1.22.0 of OpenTelemetry.Instrumentation.AWSLambda ([#820](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/820))
  * Fixed baggage from one invocation being visible to other invocations that
    the execution environment processes at the same time (Lambda Managed
    Instances), and to later invocations. Baggage remains isolated while
    stopping the span and flushing traces.
    ([#6183](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/6183))
  * Baggage from the last record of an `SQSEvent` batch is no longer applied to
    the whole invocation when `SetParentFromBatch` is enabled and the records of
    the batch carry different baggage. Baggage from an `SNSEvent` is only
    applied when it holds a single record.
    ([#6182](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/6182))
  * Raised the minimum `System.Text.Json` version to `10.0.16` to address
    [CVE-2026-128145](https://github.com/advisories/GHSA-jhxf-6qff-p2jg).
    ([#6220](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/6220))
* Use 1.22.0 of OpenTelemetry.Instrumentation.AspNetCore ([#820](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/820))
  * Fixed samplers not seeing request attributes, such as `http.request.method`
    and `url.path`, when a non-W3C propagator (for example B3) extracts a parent
    that ASP.NET Core did not see.
    ([#6105](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/6105))
  * `url.query` no longer starts with `?`, matching the semantic conventions.
    For example, `?a=Redacted` is now `a=Redacted`.
    ([#6105](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/6105))
* Use 1.22.0-beta.1 of OpenTelemetry.Instrumentation.EntityFrameworkCore ([#820](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/820))
  * Fixed `server.address` and `peer.service` being set to a meaningless value,
    such as the first directory of the path, from the path to the database file
    when using SQLite. These attributes are no longer set for SQLite.
    ([#6076](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/6076))
  * Start command spans after the connection opens and preserve the caller's
    trace context when commands finish, including after tracer provider
    disposal.
    ([#6233](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/6233))
  * Sanitize SQL for supported providers when EF diagnostics omit `DbContext`.
    ([#6233](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/6233))
  * Recognize more SQLite, MySQL, Db2, and SQL Server commands without a
    `DbContext` and use dedicated PostgreSQL and Db2 SQL dialects.
    ([#6254](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/6254))
* Use 1.22.0-beta.1 of OpenTelemetry.Instrumentation.GrpcNetClient ([#820](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/820))
  * Fixed `rpc.method` and the span name for a method path that is not in the
    `/service/method` form. They are now `_OTHER` and `grpc`, and
    `rpc.method_original` has the method name.
    ([#6109](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/6109))
* Use 1.22.0-beta.1 of OpenTelemetry.Instrumentation.Hangfire ([#820](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/820))
  * Fixed activities started by a job excluded by `Filter` being collected as
    new root traces. The unrecorded job activity now stays current until the job
    completes, so the default sampler drops them.
    ([#6110](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/6110))
  * Fixed a failure while starting or stopping the job activity, such as a
    throwing propagator, `ActivityStarted` or `ActivityStopped` listener,
    failing the job and leaving the activity running or current. The failure is
    now logged instead. A job whose activity fails to start runs without one,
    and the failed activity is not exported.
    ([#6111](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/6111))
  * Fixed a `DisplayNameFunc` that throws or returns `null` failing the job.
    The default display name is used instead.
    ([#6111](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/6111))
  * Fixed a propagated context that cannot be read from the job parameters
    failing the job. The failure is now logged and the job activity starts a new
    trace.
    ([#6111](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/6111))
* Use 1.22.0 of OpenTelemetry.Instrumentation.Http ([#820](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/820))
  * Fixed incomplete HTTP client telemetry for failed .NET Framework
    `HttpWebRequest` uploads and corrected how .NET Framework reports server
    authority for requests with a custom `Host` header. HTTP client duration
    metrics on .NET Framework retain the original server authority across
    redirects. Both the .NET Framework and legacy DiagnosticSource duration
    metrics include `server.port` for default ports.
    ([#6230](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/6230))
* Use 1.22.0-beta.1 of OpenTelemetry.Resources.Container ([#820](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/820))
  * Fixed `container.id` not being reported on Amazon ECS on Fargate, where
    the container id in the cgroup path is `<task id>-<number>` instead of 64
    hexadecimal characters.
    ([#6202](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/6202))
* Use 1.22.0-beta.1 of OpenTelemetry.Instrumentation.Owin ([#820](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/820))
  * Fixed the OWIN middleware applying the baggage received with one request to
    other requests.
    ([#6181](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/6181))
* Use 1.22.0 of OpenTelemetry.Instrumentation.SqlClient ([#820](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/820))
  * Keep command spans and duration metrics tied to the correct execution.
    ([#6233](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/6233))
  * Prevent recursive trace context propagation. Keep tracing application
    queries that match the internal propagation query.
    ([#6233](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/6233))
* Use 1.22.0-beta.1 of OpenTelemetry.Instrumentation.StackExchangeRedis ([#820](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/820))
  * Raise the minimum `StackExchange.Redis` version to `2.13.26`. Applications
    using `StackExchange.Redis` 3.x need `3.5.15` or later for the security fix.
    Mitigates [GHSA-xwcw-j975-4rq6](https://github.com/seredis/StackExchange.Redis/security/advisories/GHSA-xwcw-j975-4rq6).
    ([#6255](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/6255))
* Use 1.22.0-beta.1 of OpenTelemetry.Instrumentation.Wcf ([#820](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/820))
  * Isolated WCF server activities and baggage to their request execution
    contexts.
    ([#6142](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/6142))
  * Isolated outgoing WCF request completion and callbacks from unrelated
    activity and baggage contexts.
    ([#6232](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/6232))

## 1.15.0

### BREAKING CHANGES

* Drop support for `net8.0` and add support for `net11.0` ([#449](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/449))
  * **Breaking Change**: The `Grafana.OpenTelemetry` and
    `Grafana.OpenTelemetry.Base` packages now target `net11.0`, `net10.0`,
    `netstandard2.0` and `net462`. The `net8.0` target is no longer included,
    consistent with the upstream OpenTelemetry packages which have dropped
    support for `net8.0` and `net9.0`.
  * `Grafana.OpenTelemetry.Base` now depends on
    `Microsoft.Extensions.Configuration.EnvironmentVariables` and requires
    `System.Text.Json` 10.0.0 or later on `netstandard2.0` and `net462`.
* Use 1.21.0 of OpenTelemetry ([#449](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/449))
  * **Breaking Change** Dropped support for `net8.0` and `net9.0`.
    ([#6899](https://github.com/open-telemetry/opentelemetry-dotnet/pull/6899))
  * **Breaking Change** `OTEL_DIAGNOSTICS.json` now writes rolling
    `otel-dotnet-*.log` files in the standard entry format instead of a circular
    `{executable}.{pid}.log` file. `FileSize` is split evenly across two
    retained files, so total disk usage stays close to the configured limit.
    `FormatMessage` is now ignored; messages are always formatted.
    Provider-configured sinks, including those enabled through environment
    variables, override the JSON configuration with a warning event. Writes are
    asynchronous and may drop entries when the bounded queue fills.
    ([#7997](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7997))
* Use 1.21.0 of OpenTelemetry.Exporter.OpenTelemetryProtocol ([#449](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/449))
  * **Breaking Change** Dropped support for `net8.0` and `net9.0`.
    ([#6899](https://github.com/open-telemetry/opentelemetry-dotnet/pull/6899))
  * **Breaking:** The span status description (`Activity.StatusDescription` or
    the `otel.status_description` tag) is now truncated to the configured span
    attribute value length limit (for example
    `OTEL_SPAN_ATTRIBUTE_VALUE_LENGTH_LIMIT`) instead of being exported in full.
    ([#7995](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7995))
  * **Breaking:** When running on .NET on non-Windows platforms, creating the
    exporter with the experimental disk retry feature enabled now throws an
    `UnauthorizedAccessException` if the retry directory could be changed by
    another user. The retry directory must be owned by the current user and must
    not be writable by its group or by other users. Each directory and symbolic
    link in its path must be owned by the current user or by root, and those
    directories must not be writable by their group or by other users unless
    they have the sticky bit set (such as `/tmp`). These checks can be disabled
    by setting the new `OTEL_DOTNET_EXPERIMENTAL_OTLP_DISK_RETRY_CHECK_PERMISSIONS`
    setting to `false`.
    ([#7964](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7964))
* Use 1.21.0 of OpenTelemetry.Instrumentation.AWS ([#449](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/449))
  * **Breaking Change**: Update latest AWS Semantic Conventions to 1.45.0
    (`SemanticConventionVersion.V1_45_0`). SNS and SQS spans now use
    `messaging.system.name` instead of `messaging.system`, and SQS spans use the
    value `aws.sqs` instead of `aws_sqs`. Spans for sending a single message
    (`SQS.SendMessage` and `SNS.Publish`) now use `ActivityKind.Producer` when
    their context is injected into the message. Messages with an existing
    creation context retain `ActivityKind.Client` and link to that context.
    Messages that the context cannot be injected into, such as those that
    already have the maximum number of message attributes or an attribute with
    the same name as one that would be injected, also use `ActivityKind.Client`,
    with no link. Spans for `SendMessageBatch` and `PublishBatch` now set
    `messaging.batch.message_count`, as do spans for `ReceiveMessage` with the
    number of messages received.
    ([#5832](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5832))
  * **Breaking Change** Dropped support for `net8.0` and `net9.0`.
    ([#3867](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/3867))
* Use 1.21.0 of OpenTelemetry.Instrumentation.AWSLambda ([#449](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/449))
  * **Breaking Change**: Update latest AWS Semantic Conventions to 1.45.0
    (`SemanticConventionVersion.V1_45_0`). Spans now use `faas.invocation.id`
    instead of `faas.invocation_id`.
    ([#5832](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5832))
  * **Breaking Change** Dropped support for `net8.0` and `net9.0`.
    ([#3867](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/3867))
* Use 1.21.0 of OpenTelemetry.Extensions.Hosting ([#449](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/449))
  * **Breaking Change** Dropped support for `net8.0` and `net9.0`.
    ([#6899](https://github.com/open-telemetry/opentelemetry-dotnet/pull/6899))
* Dropped support for `net8.0` and `net9.0` in the following packages
  ([#449](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/449)):
  * OpenTelemetry.Instrumentation.AspNet 1.21.0
  * OpenTelemetry.Instrumentation.AspNetCore 1.21.0
  * OpenTelemetry.Instrumentation.Cassandra 1.0.0-beta.13
  * OpenTelemetry.Instrumentation.EntityFrameworkCore 1.21.0-beta.1
  * OpenTelemetry.Instrumentation.GrpcNetClient 1.21.0-beta.1
  * OpenTelemetry.Instrumentation.Hangfire 1.21.0-beta.1
  * OpenTelemetry.Instrumentation.Http 1.21.0
  * OpenTelemetry.Instrumentation.Owin 1.21.0-beta.1
  * OpenTelemetry.Instrumentation.Process 1.21.0-rc.1
  * OpenTelemetry.Instrumentation.Quartz 1.21.0-beta.1
  * OpenTelemetry.Instrumentation.Runtime 1.21.0
  * OpenTelemetry.Instrumentation.SqlClient 1.21.0
  * OpenTelemetry.Instrumentation.StackExchangeRedis 1.21.0-beta.1
  * OpenTelemetry.Instrumentation.Wcf 1.21.0-beta.1
  * OpenTelemetry.Resources.Container 1.21.0-beta.1
  * OpenTelemetry.Resources.Host 1.21.0-beta.1
  * OpenTelemetry.Resources.OperatingSystem 1.21.0-beta.1
  * OpenTelemetry.Resources.Process 1.21.0-rc.1
  * OpenTelemetry.Resources.ProcessRuntime 1.21.0-beta.1

### New features

* Add support for .NET 11.0 ([#449](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/449))
  * Add `net11.0` as a target framework of `Grafana.OpenTelemetry` and
    `Grafana.OpenTelemetry.Base`.
  * Upstream packages now also include support for .NET 11.0
    ([#6899](https://github.com/open-telemetry/opentelemetry-dotnet/pull/6899),
    [#3867](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/3867)).
* Use 1.21.0 of OpenTelemetry ([#449](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/449))
  * Added support for enabling `ActivitySource`s from configuration using the
    `Microsoft.Extensions.Diagnostics` tracing APIs introduced in .NET 11 (for
    example, `services.AddTracing(b => b.AddConfiguration(section))`).
    Activities from sources enabled this way are processed by the OpenTelemetry
    `TracerProvider` registered through `AddOpenTelemetry().WithTracing()`.
    Not supported when targeting `net10.0`.
    ([#6899](https://github.com/open-telemetry/opentelemetry-dotnet/pull/6899))
  * `OpenTelemetryLoggerOptions` is now bound from the `Logging:OpenTelemetry`
    configuration section using the configuration binding source generator
    instead of reflection, making it fully trim and Native AOT compatible. An
    empty value for a boolean option is now ignored on all target frameworks
    rather than throwing on some, depending on the version of
    `Microsoft.Extensions.Configuration.Binder` in use.
    ([#8100](https://github.com/open-telemetry/opentelemetry-dotnet/pull/8100))
  * `SelfDiagnosticsOptions` is now automatically bound from the
    `OpenTelemetry:SelfDiagnostics` configuration section, when present.
    ([#8008](https://github.com/open-telemetry/opentelemetry-dotnet/pull/8008))
  * `OTEL_DIAGNOSTICS.json` now uses the `SelfDiagnosticsOptions` pipeline,
    adding configuration warnings and a redacted environment snapshot to each
    file's preamble. `Verbose` and `LogAlways` also log loaded assemblies.
    File-open failures are reported on standard error.
    ([#7997](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7997))
  * Added support for batching the metric points exported by
    `PeriodicExportingMetricReader`. When a maximum export batch size is set,
    using the new constructor overload or
    `PeriodicExportingMetricReaderOptions.MaxExportBatchSize`, the metric points
    of each collection are split into batches of at most that many metric
    points, even if that splits up the metric points of a single metric. The
    batches are exported serially with the export timeout applying to each
    export. It can also be configured with the
    `OTEL_METRIC_EXPORT_MAX_BATCH_SIZE` environment variable.
    ([#8053](https://github.com/open-telemetry/opentelemetry-dotnet/pull/8053))
  * Added `Sampler.Shutdown` and the overridable `Sampler.OnShutdown` to allow
    samplers to release resources. `TracerProvider` now calls `Shutdown` on its
    sampler when it is shut down or disposed, and `ParentBasedSampler` and
    `AlwaysRecordSampler` call `Shutdown` on the samplers they delegate to. The
    `TracerProvider` now disposes of its sampler after its listener has stopped
    calling the sampler, rather than before the processors are shut down.
    ([#8060](https://github.com/open-telemetry/opentelemetry-dotnet/pull/8060))
  * The timeout passed to `MetricReader.Collect()` (for example by
    `MeterProvider.ForceFlush()`), the `ExportTimeoutMilliseconds` of
    `PeriodicExportingMetricReader` and the `ExporterTimeoutMilliseconds` of
    `BatchExportProcessor<T>` are now made available to the exporter instead of
    being ignored once the export has started, so that the OTLP exporter can
    cancel an export which runs past the timeout.
    ([#7996](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7996))
  * Updated the schema URL of resources created by the SDK to use OpenTelemetry
    Semantic Conventions version `1.45.0`.
    ([#8079](https://github.com/open-telemetry/opentelemetry-dotnet/pull/8079))
* Use 1.21.0 of OpenTelemetry.Exporter.OpenTelemetryProtocol ([#449](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/449))
  * Added support for batching the metric points exported by the periodic
    exporting metric reader. Set
    `PeriodicExportingMetricReaderOptions.MaxExportBatchSize` to limit the
    number of metric points in each exported batch. It can also be configured
    with the `OTEL_METRIC_EXPORT_MAX_BATCH_SIZE` environment variable.
    ([#8053](https://github.com/open-telemetry/opentelemetry-dotnet/pull/8053))
  * Attribute values implementing `IUtf8SpanFormattable` (.NET 10+) that are not
    already handled as a built-in type are now formatted directly into the
    export buffer with `TryFormat` and exported as string attributes, instead of
    through `ToString()`.
    ([#7929](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7929))
  * Redacted nonstandard OTLP endpoint paths in internal diagnostic logs with
    `[REDACTED]`, while retaining standard HTTP and gRPC service paths.
    ([#8016](https://github.com/open-telemetry/opentelemetry-dotnet/pull/8016))
  * The retry delay in the `grpc-status-details-bin` trailer of a gRPC response
    is now ignored if the status code in the details contradicts the
    `grpc-status` of the response.
    ([#8078](https://github.com/open-telemetry/opentelemetry-dotnet/pull/8078))
* Use 1.21.0 of OpenTelemetry.Extensions.Hosting ([#449](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/449))
  * The OpenTelemetry providers are now initialized in
    `IHostedLifecycleService.StartingAsync` instead of
    `IHostedService.StartAsync` so that telemetry emitted by other hosted
    services during `StartingAsync` is captured.
    `ITelemetryHostInitializer.Initialize()` is invoked only once per host
    start.
    ([#7998](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7998))
  * Updated the schema URL of resources created by the host environment resource
    detector to use OpenTelemetry Semantic Conventions version `1.45.0`.
    ([#8079](https://github.com/open-telemetry/opentelemetry-dotnet/pull/8079))
* Use 1.21.0-rc.1 of OpenTelemetry.Instrumentation.Process ([#449](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/449))
  * Updated Semantic Conventions version to `1.45.0`.
    ([#5833](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5833))
* Use 1.21.0-beta.1 of OpenTelemetry.Resources.Container ([#449](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/449))
  * Updated Semantic Conventions version to `1.45.0`.
    ([#5833](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5833))
* Use 1.21.0-beta.1 of OpenTelemetry.Resources.Host ([#449](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/449))
  * Updated Semantic Conventions version to `1.45.0`.
    ([#5833](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5833))
  * Added `host.id` on FreeBSD.
    ([#5943](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5943))
* Use 1.21.0-beta.1 of OpenTelemetry.Resources.OperatingSystem ([#449](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/449))
  * Updated Semantic Conventions version to `1.45.0`.
    ([#5833](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5833))
* Use 1.21.0-rc.1 of OpenTelemetry.Resources.Process ([#449](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/449))
  * Updated Semantic Conventions version to `1.45.0`.
    ([#5833](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5833))
* Use 1.21.0-beta.1 of OpenTelemetry.Resources.ProcessRuntime ([#449](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/449))
  * Updated Semantic Conventions version to `1.45.0`.
    ([#5833](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5833))

### Bug Fixes

* Use 1.21.0 of OpenTelemetry ([#449](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/449))
  * Fixed the self-diagnostics environment snapshot leaving a dangling comma in
    a redacted `OTEL_RESOURCE_ATTRIBUTES` value when it contained empty
    entries.
    ([#8104](https://github.com/open-telemetry/opentelemetry-dotnet/pull/8104))
  * Fixed an exception when downscaling empty exponential histogram buckets
    after a reset.
    ([#8064](https://github.com/open-telemetry/opentelemetry-dotnet/pull/8064))
  * Fixed tracing callbacks continuing after provider shutdown or disposal on
    older target frameworks.
    ([#8065](https://github.com/open-telemetry/opentelemetry-dotnet/pull/8065))
  * Fixed initialization failures when environment variable access is denied.
    Configuration reloads retain the last successful values when access is
    denied.
    ([#8070](https://github.com/open-telemetry/opentelemetry-dotnet/pull/8070))
  * Fixed a source, meter or legacy activity name with a trailing line feed
    matching a wildcard pattern which does not end in a wildcard.
    ([#8074](https://github.com/open-telemetry/opentelemetry-dotnet/pull/8074))
  * Fixed `OTEL_RESOURCE_ATTRIBUTES` values being decoded as form data, which
    changed a `+` to a space. Values are now only percent-decoded, as defined by
    the Resource SDK specification.
    ([#8074](https://github.com/open-telemetry/opentelemetry-dotnet/pull/8074))
  * Fixed `PeriodicExportingMetricReader` exporting a collection which was still
    in progress when `Shutdown()` timed out to its exporter after the exporter
    had been shut down.
    ([#8053](https://github.com/open-telemetry/opentelemetry-dotnet/pull/8053))
  * Fixed `PeriodicExportingMetricReader` not making its final collection when
    `Shutdown()` was called before its background task had started running on
    platforms where threading is not available, such as browsers.
    ([#8053](https://github.com/open-telemetry/opentelemetry-dotnet/pull/8053))
  * Fixed a race in the self-diagnostics sink dispatcher where disposing it
    while its pump thread was exiting could throw `ArgumentNullException` on
    .NET Framework.
    ([#7983](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7983))
  * Fixed a race where collecting a metric with delta temporality concurrently
    with the creation of a new `MetricPoint` could reclaim the `MetricPoint`
    while it was being created, losing the measurement.
    ([#8019](https://github.com/open-telemetry/opentelemetry-dotnet/pull/8019))
  * Fixed a race where collecting a metric with delta temporality could export
    the same series twice in a single collection.
    ([#8019](https://github.com/open-telemetry/opentelemetry-dotnet/pull/8019))
  * Fixed a race where collecting a cumulative metric concurrently with the
    creation of a new `MetricPoint` could export a `MetricPoint` that was not
    yet fully initialized, which could cause a `NullReferenceException` when
    enumerating `Tags`.
    ([#8018](https://github.com/open-telemetry/opentelemetry-dotnet/pull/8018))
  * Fixed wildcard matching timeouts that could prevent configured source,
    meter, legacy activity, or metric view patterns from matching.
    ([#8014](https://github.com/open-telemetry/opentelemetry-dotnet/pull/8014))
* Use 1.21.0 of OpenTelemetry.Exporter.OpenTelemetryProtocol ([#449](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/449))
  * Fixed unbounded resource serialization buffer growth and incorrect buffer
    reuse after buffer allocation failures.
    ([#8069](https://github.com/open-telemetry/opentelemetry-dotnet/pull/8069))
  * Fixed exporter option initialization failing when environment variable
    access is denied.
    ([#8070](https://github.com/open-telemetry/opentelemetry-dotnet/pull/8070))
  * Fixed `OTEL_EXPORTER_OTLP_HEADERS` (and the `Headers` option) being decoded
    before it was split into headers, so that a percent-encoded `,` in a value
    started a new header and encoded leading or trailing whitespace was removed.
    ([#8075](https://github.com/open-telemetry/opentelemetry-dotnet/pull/8075))
  * Fixed the retry delay of a gRPC response being ignored or misread when a
    length which does not fit in an `int` was truncated instead of being
    rejected, when a field did not have the wire type that its number defines,
    when the `retry_delay` field was repeated, or when the
    `grpc-status-details-bin` trailer was Base64-encoded without padding, as
    emitted by gRPC-Go.
    ([#8075](https://github.com/open-telemetry/opentelemetry-dotnet/pull/8075))
  * An `OutOfMemoryException` thrown while converting an attribute value to a
    string is no longer swallowed and the attribute dropped; it now propagates.
    ([#7929](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7929))
  * Fixed string attribute values truncated by an attribute value length limit
    ending in half of a surrogate pair. The truncated value now ends before the
    pair instead.
    ([#7929](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7929))
  * Fixed experimental in-memory retries exceeding the export timeout when a
    retried request stalls.
    ([#7977](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7977))
  * Fixed exports continuing until `OtlpExporterOptions.TimeoutMilliseconds`
    elapsed when a shorter timeout applied to them, such as the timeout passed
    to `MeterProvider.ForceFlush()`,
    `PeriodicExportingMetricReaderOptions.ExportTimeoutMilliseconds`
    (`OTEL_METRIC_EXPORT_TIMEOUT`) or
    `BatchExportProcessorOptions<T>.ExporterTimeoutMilliseconds`
    (`OTEL_BSP_EXPORT_TIMEOUT`, `OTEL_BLRP_EXPORT_TIMEOUT`). The request is now
    canceled when the shorter of the timeouts elapses. The time taken to
    serialize the telemetry now counts towards the timeout, and no request is
    sent once it has elapsed.
    ([#7996](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7996))
  * Fixed arrays of string-valued key/value pairs being exported as arrays of
    strings instead of maps.
    ([#7694](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7694))
* Use 1.21.0 of OpenTelemetry.Extensions.Hosting ([#449](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/449))
  * Fixed host resource detection throwing `SecurityException` when
    configuration values cannot be read.
    ([#8070](https://github.com/open-telemetry/opentelemetry-dotnet/pull/8070))
* Use 1.21.0 of OpenTelemetry.Instrumentation.AWS ([#449](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/449))
  * Fixed SQS and SNS `MessageAttributes` that are reused across sends carrying
    the trace context and baggage of the first send. The instrumentation no
    longer modifies the application's `MessageAttributes` dictionary, and the
    request's `MessageAttributes` is now a different instance after a send.
    ([#5867](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5867))
* Use 1.21.0-beta.1 of OpenTelemetry.Resources.Container ([#449](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/449))
  * Fixed `container.id` being reported as the id of the pod sandbox rather than
    the id of the container when running in Kubernetes with containerd and
    cgroup v2. The id of the pod sandbox is shared by all containers in the pod,
    so it is no longer used. The id is now only reported when it can be
    determined reliably, which includes CRI-O and containerd cgroup paths.
    ([#5947](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5947))

## 1.14.1

### BREAKING CHANGES

* Use 1.20.2-beta.1 of OpenTelemetry.Instrumentation.Owin ([#772](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/772))
  * **Breaking Change**: The `http.server.request.duration` metric no longer
    includes the `http.request.method_original` tag, and records only the
    normalized `http.request.method`.
    ([#5880](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5880))

### New features

* Use 1.20.3 of OpenTelemetry.Instrumentation.AspNet ([#772](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/772))
  * Updated Semantic Conventions version to `1.45.0`.
    ([#5833](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5833))
* Use 1.20.2-beta.1 of OpenTelemetry.Instrumentation.EntityFrameworkCore ([#772](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/772))
  * Updated database Semantic Conventions to version `1.45.0` when
    `OTEL_SEMCONV_STABILITY_OPT_IN` includes `database` or `database/dup`.
    ([#5833](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5833))
  * `db.query.summary` now captures delimited identifiers (for example
    `[Orders]`) wherever undelimited identifiers are captured, not only after
    `FROM`.
    ([#5816](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5816))
  * `db.query.summary` now captures multi-part names that mix delimited and
    undelimited parts or contain whitespace around periods. Span names may change
    as a result.
    ([#5822](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5822))
  * `db.query.summary` now includes the table name for `TRUNCATE` statements,
    with or without `TABLE`.
    ([#5822](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5822))
  * Sanitized SQL statements longer than 8192 characters are no longer cached.
    ([#5869](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5869))
  * Extended login and user name redaction to more `CREATE`, `ALTER`, `DROP`,
    MySQL account list and `RENAME USER` forms, and redacted Oracle passwords in
    `IDENTIFIED BY` and `REPLACE` clauses and Teradata `PASSWORD =` values.
    ([#5905](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5905))
* Use 1.20.2-beta.1 of OpenTelemetry.Instrumentation.Hangfire ([#772](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/772))
  * Added `EnrichWithBackgroundJob` and `CustomStateMappings` to
    `HangfireMetricsInstrumentationOptions`. Use them to add custom attributes to
    the metrics and to count jobs in custom Hangfire states.
    ([#5810](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5810))
* Use 1.20.2 of OpenTelemetry.Instrumentation.Http ([#772](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/772))
  * Updated Semantic Conventions version to `1.45.0`.
    ([#5833](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5833))
* Use 1.20.2-beta.1 of OpenTelemetry.Instrumentation.Owin ([#772](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/772))
  * Updated Semantic Conventions version to `1.45.0`.
    ([#5833](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5833))
* Use 1.20.2 of OpenTelemetry.Instrumentation.SqlClient ([#772](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/772))
  * Updated Semantic Conventions version to `1.45.0`.
    ([#5833](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5833))
  * `db.query.summary` now captures delimited identifiers (for example
    `[Orders]`) wherever undelimited identifiers are captured, not only after
    `FROM`.
    ([#5816](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5816))
  * `db.query.summary` now captures multi-part names that mix delimited and
    undelimited parts or contain whitespace around periods, and trailing periods
    are removed from summaries. Span names may change as a result.
    ([#5822](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5822))
  * `db.query.summary` now includes the table name for `TRUNCATE` statements,
    with or without `TABLE`.
    ([#5822](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5822))
  * Sanitized SQL statements longer than 8192 characters are no longer cached.
    ([#5869](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5869))
  * `db.client.operation.duration` attributes are no longer affected by tags set
    on the command's activity by processors or `EnrichWithSqlCommand`.
    ([#5865](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5865))
  * Extended login and user name redaction to more `CREATE`, `ALTER` and `DROP`
    positions, including `FOR LOGIN` and `WITH NAME =`, and names with combining
    marks.
    ([#5905](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5905))

### Bug Fixes

* Use 1.20.3 of OpenTelemetry.Instrumentation.AspNet ([#772](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/772))
  * Fixed `http.route` and the span name containing the `controller` and `action`
    values from the request URL for conventional MVC and WebAPI routes. The names
    are now only used once a request for them has completed successfully, otherwise
    the `{controller}` and `{action}` tokens of the route template are reported.
    ([#5858](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5858))
* Use 1.20.2 of OpenTelemetry.Instrumentation.AspNetCore ([#772](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/772))
  * Fixed `http.route` and the span name being set to text taken from the
    request path. Route values from endpoints without a route template, such as
    `MapFallbackToController`, no longer feed these fields. The page route value
    now applies only as a fallback for Razor Pages with an empty template.
    ([#5929](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5929))
  * Routes longer than 256 characters are no longer added to the cache of span
    display names, which stops request-derived routes from retaining unbounded
    memory for the life of the process.
    ([#5929](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5929))
* Use 1.20.3 of OpenTelemetry.Instrumentation.AWS ([#772](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/772))
* Use 1.20.3 of OpenTelemetry.Instrumentation.AWSLambda ([#772](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/772))
  * Fixed `server.address` and `server.port` not being recorded correctly for HTTP
    requests with an IPv6 address in the `Host` header (e.g. `[::1]:8080`).
    ([#5788](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5788))
* Use 1.20.2-beta.1 of OpenTelemetry.Instrumentation.EntityFrameworkCore ([#772](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/772))
  * Fixed suppressed or unsampled nested commands enriching or stopping an outer
    command's activity.
    ([#5821](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5821))
  * Fixed a bracketed identifier containing quotes and a comment marker (for
    example `[Orders''--]`) being parsed as SQL, and sped up sanitizing
    statements with many unterminated `IN (` lists. Literals in more bracketed
    value lists are now sanitized.
    ([#5827](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5827))
  * Fixed `db.query.summary` for identifiers that begin with SQL keywords and
    for login or user statements in multi-statement commands.
    ([#5905](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5905))
  * Fixed SQL sanitization for Cloud Spanner, Firebird, SQL Server, SQLite,
    PostgreSQL, MySQL, MariaDB and Oracle, including dollar-prefixed identifiers
    and parameters, binary, octal, hexadecimal and digit-separator literals,
    comments, and executable comments.
    ([#5905](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5905))
  * Fixed literals in malformed SQL Server queries not being sanitized when
    escaped brackets extend an identifier beyond 128 characters.
    ([#5905](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5905))
* Use 1.20.2-beta.1 of OpenTelemetry.Instrumentation.Hangfire ([#772](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/772))
  * Fixed failed jobs exporting the exception message as the span status
    description. The message is now only recorded when `RecordException` is
    enabled.
    ([#5884](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5884))
  * Fixed baggage from a job being visible to work started by other jobs
    performed on the same worker.
    ([#5886](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5886))
  * Fixed `workflow.execution.duration` for the `executing` state. It included
    the time of other measurements of this instrumentation, for example the
    database query that `RecordQueueLatency` adds.
    ([#5810](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5810))
* Use 1.20.2 of OpenTelemetry.Instrumentation.Http ([#772](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/772))
  * Fixed an issue on .NET Framework where an asynchronous `HttpWebRequest`
    (including `HttpClient`) that waited for a free connection could be sent with
    the trace context and baggage of another request.
    ([#5873](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5873))
* Use 1.20.2 of OpenTelemetry.Instrumentation.SqlClient ([#772](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/772))
  * Fixed a bracketed identifier containing quotes and a comment marker being
    parsed as SQL, which truncated sanitized text, and sped up sanitizing
    statements with many unterminated `IN (` lists. Literals in more bracketed
    value lists are now sanitized.
    ([#5827](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5827))
  * Fixed a memory leak on .NET Framework when a command executed
    asynchronously fails before it is sent.
    ([#5872](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5872))
  * An asynchronously executed command is no longer left as `Activity.Current`
    after completion, so later commands are no longer nested under it. Use the
    `activity` argument of `EnrichWithSqlCommand` instead.
    ([#5866](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5866))
  * Fixed a memory leak on .NET when an asynchronous command starts with an
    already-cancelled `CancellationToken` and has no activity.
    ([#5924](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5924))
  * Fixed `db.query.summary` for identifiers that begin with SQL keywords and
    for login or user statements in multi-statement commands.
    ([#5905](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5905))
  * Fixed sanitization after bracketed identifiers containing apostrophes and
    after dollar signs in identifiers, temporary table names and variables.
    ([#5905](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5905))
  * Fixed sanitization of hexadecimal literals preceded by a unary plus.
    ([#5905](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5905))
  * Fixed literals in malformed SQL Server queries not being sanitized when
    escaped brackets extend an identifier beyond 128 characters.
    ([#5905](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5905))
* Use 1.20.1-beta.2 of OpenTelemetry.Instrumentation.Wcf ([#772](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/772))
  * Fixed an issue where a late reply or the telemetry timeout for a failed
    outgoing duplex request could stop the client activity a second time and
    record reply data on it.
    ([#5791](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5791))
  * Fixed an `ArgumentOutOfRangeException` from the telemetry timeout timer,
    which could terminate the process, for outgoing duplex requests with a send
    timeout longer than about 49 days, such as `TimeSpan.MaxValue`.
    ([#5841](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5841))
  * Fixed exceptions thrown while completing timed out outgoing duplex requests
    escaping the timeout timer's thread, where they could terminate the process.
    They are now reported through the `OpenTelemetry-Instrumentation-Wcf` event
    source.
    ([#5841](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5841))
  * Fixed outgoing duplex requests that never received a reply, and their
    activities, being tracked indefinitely when their channel was closed,
    aborted or faulted. They are now completed when the channel goes away.
    ([#5841](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5841))
  * Fixed an issue where outgoing requests that share an
    `HttpRequestMessageProperty` instance leaked `traceparent`, `tracestate` and
    `baggage` HTTP headers from one call to later calls.
    ([#5860](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5860))

## 1.14.0

### BREAKING CHANGES

* Use 1.20.1 of OpenTelemetry.Exporter.OpenTelemetryProtocol ([#749](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/749))
  * **Breaking:** `HttpClient` instances created by the exporter directly no
    longer follow HTTP redirects. A `3xx` response is now treated as a failed
    export. See [Configure HttpClient](https://github.com/open-telemetry/opentelemetry-dotnet/blob/main/src/OpenTelemetry.Exporter.OpenTelemetryProtocol/README.md#configure-httpclient)
    to prevent `HttpClient` created by `IHttpClientFactory` from following
    redirects.
    ([#7958](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7958))
  * **Breaking:** Fixed telemetry stored by the experimental disk retry feature
    for one exporter being resent by another exporter for the same signal to its
    own endpoint and with its own headers. Disk retry storage is now additionally
    separated by a subdirectory derived from the exporter's `Protocol`,
    `Endpoint` and `Headers`. Telemetry stored on disk by earlier versions is
    not resent.
    ([#7972](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7972))
  * **Breaking:** `byte[]` attributes longer than the configured attribute value
    length limit (for example `OTEL_ATTRIBUTE_VALUE_LENGTH_LIMIT`) are now
    truncated to that many bytes instead of being exported in full.
    ([#7893](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7893))
  * **Breaking:** `OTEL_EVENT_ATTRIBUTE_COUNT_LIMIT` and
    `OTEL_LINK_ATTRIBUTE_COUNT_LIMIT` now fall back to
    `OTEL_ATTRIBUTE_COUNT_LIMIT` (then the default of 128) when not set, instead
    of falling back to `OTEL_SPAN_ATTRIBUTE_COUNT_LIMIT`.
    ([#7894](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7894))
  * **Breaking:** Instrumentation scope attributes exported from
    `ActivitySource.Tags` are now limited by `OTEL_ATTRIBUTE_COUNT_LIMIT` instead
    of `OTEL_SPAN_ATTRIBUTE_COUNT_LIMIT`. Only applications that set
    `OTEL_SPAN_ATTRIBUTE_COUNT_LIMIT` to a different value from
    `OTEL_ATTRIBUTE_COUNT_LIMIT` are affected.
    ([#7902](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7902))
* Use 1.20.1-beta.1 of OpenTelemetry.Instrumentation.GrpcNetClient ([#749](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/749))
  * **Breaking Change**: Context is now propagated regardless of
    `SuppressDownstreamInstrumentation`. Without HttpClient instrumentation,
    downstream spans are parented to the gRPC client span and baggage is
    propagated. With HttpClient instrumentation and only `TraceContextPropagator`,
    downstream spans are parented to the gRPC client span instead of the
    HttpClient span.
    ([#5327](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5327))

### New features

* Use 1.20.1 of OpenTelemetry ([#749](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/749))
  * Added `TracerProviderBuilder.ConfigureSampler` which receives the resolved
    `Sampler` whether set programmatically, via `OTEL_TRACES_SAMPLER`, or by
    default, and returns a replacement. Intended for library authors who need to
    influence sampling without overriding a sampler the application has
    configured.
    ([#7780](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7780))
  * Added improved self-diagnostics logging to improve the support experience.
    The new `SelfDiagnosticsOptions` class configures a rolling file sink and a
    console sink through the standard options pipeline. Sinks are off by default.
    ([#7588](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7588))
  * Added `OpenTelemetryLoggerOptions.Version` and
    `OpenTelemetryLoggerOptions.SchemaUrl` options to set an
    instrumentation library version and schema URL applied to logs emitted via
    the `Microsoft.Extensions.Logging` `ILogger` integration.
    ([#7727](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7727))
  * Self-diagnostic features are explicitly disabled on browser-based
    platforms (e.g. Blazor) and are now non-functional. Previously, attempting
    to enable self-diagnostics on such platforms would result in an exception
    at runtime.
    ([#7799](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7799))
  * Bounded the internal cache of `Logger` scopes keyed by instrumentation to
    avoid unbounded growth.
    ([#7727](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7727))
  * Improved metric collection performance after metric streams are removed by
    compacting metric storage during collection.
    ([#7945](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7945))
  * Improve the assignment of values to exponential histogram buckets when the
    value is near a bucket boundary by using a pre-computed lookup table.
    ([#7911](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7911))
  * Self-diagnostics log files, whether configured through `OTEL_DIAGNOSTICS.json`
    or `SelfDiagnosticsOptions`, are now always created as new files.
    ([#7968](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7968))
  * Self-diagnostics messages written to the sinks configured by
    `SelfDiagnosticsOptions` are now truncated to 16,384 characters so that the
    memory used by entries waiting to be written is bounded.
    ([#7969](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7969))
  * The self-diagnostics file sink now creates its log directory and log files
    so that only the owner can access them (`0700`/`0600`) on Linux and macOS,
    instead of inheriting the process umask.
    ([#7967](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7967))
* Use 1.20.1 of OpenTelemetry.Api ([#749](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/749))
  * Added `Logger.SchemaUrl` and a `LoggerProvider.GetLogger` overload accepting
    a schema URL parameter using the new `LoggerOptions` type.
    ([#7727](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7727))
  * Optimize performance of `BaggagePropagator.Inject` on .NET Framework using
    lookup tables.
    ([#7947](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7947))
* Use 1.20.1 of OpenTelemetry.Exporter.OpenTelemetryProtocol ([#749](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/749))
  * Suppressed informational HTTP client logs from OTLP exporters by default. See
    [HttpClient logging](https://github.com/open-telemetry/opentelemetry-dotnet/blob/main/src/OpenTelemetry.Exporter.OpenTelemetryProtocol/README.md#httpclient-logging)
    for configuration overrides.
    ([#7743](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7743))
  * The OTLP log exporter now exports `schema_url` on `ScopeLogs`. Log
    records emitted from a `Logger` with a schema URL set now populate
    `ScopeLogs.schema_url` in exported OTLP requests.
    ([#7727](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7727))
  * Exponential histogram bucket counts are now serialized in the packed
    encoding, which reduces the size of the exported payload.
    ([#7897](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7897))
  * Avoid closure allocations when serializing cached metric metadata.
    ([#7841](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7841))
  * Avoid buffering the whole compressed request body in memory before sending it
    on .NET Framework when using HTTP/protobuf with gzip compression.
    ([#7879](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7879))
  * Custom TLS certificate options (custom CA trust and mTLS) and the experimental
    disk retry feature are explicitly marked as not supported on browser-based
    platforms (e.g. Blazor).
    ([#7799](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7799))
  * The value of `OTEL_EXPORTER_OTLP_ENDPOINT`, or of its signal-specific
    variants, is no longer written to the exporter's diagnostic log when it is
    not a valid URI.
    ([#7971](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7971))
  * Only the first 4 KiB of the body of an unsuccessful response is now read and
    written to the exporter's diagnostic log, instead of up to
    `MaxResponseSizeBytes`.
    ([#7969](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7969))
  * Hardened the experimental disk retry feature.
    ([#7857](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7857))
* Use 1.20.1 of OpenTelemetry.Extensions.Hosting ([#749](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/749))
* Use 1.20.1 of OpenTelemetry.Instrumentation.AspNetCore ([#749](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/749))
  * Added experimental `OTEL_DOTNET_EXPERIMENTAL_ASPNETCORE_ENABLE_NEW_ROOT_SPAN`
    to start a new root span, linked to the incoming parent, for requests that
    arrive with a parent. Available on .NET 8.0+.
    ([#5466](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5466))
  * Improved performance of incoming request instrumentation by reducing the
    cost of filtering diagnostic events, caching the parsed `server.address` and
    `server.port` values for recently seen `Host` header values and making
    route-based span display name lookups cheaper.
    ([#5467](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5467))
* Use 1.20.1 of OpenTelemetry.Instrumentation.AWS ([#749](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/749))
* Use 1.0.0-beta.12 of OpenTelemetry.Instrumentation.Cassandra ([#749](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/749))
* Use 1.20.1-beta.1 of OpenTelemetry.Instrumentation.Hangfire ([#749](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/749))
* Use 1.20.1-beta.1 of OpenTelemetry.Instrumentation.Owin ([#749](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/749))
* Use 1.20.1-rc.1 of OpenTelemetry.Instrumentation.Process ([#749](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/749))
* Use 1.20.1 of OpenTelemetry.Instrumentation.Runtime ([#749](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/749))
  * Marked `RuntimeInstrumentationOptions` and the `AddRuntimeInstrumentation`
    overload accepting configuration as obsolete because runtime instrumentation
    does not support configuration. Use `AddRuntimeInstrumentation()` instead.
    ([#5540](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5540))
* Use 1.20.1-beta.1 of OpenTelemetry.Instrumentation.StackExchangeRedis ([#749](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/749))
  * Skip calculating timing-event timestamps when
    `EnrichActivityWithTimingEvents` is disabled.
    ([#5423](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5423))
  * Adaptively poll Redis profiling sessions, draining active sessions more
    frequently and backing off while idle.
    ([#5497](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5497))
* Use 1.20.1-beta.1 of OpenTelemetry.Resources.Host ([#749](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/749))
  * Added the `host.cpu.*` resource attributes, emitted when
    `OTEL_DOTNET_EXPERIMENTAL_HOST_RESOURCE_ENABLE_CPU_INFO` is `true`.
    ([#5173](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5173))
* Use 1.20.1-beta.1 of OpenTelemetry.Resources.OperatingSystem ([#749](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/749))
* Use 1.20.1-rc.1 of OpenTelemetry.Resources.Process ([#749](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/749))
* Use 1.20.1-beta.1 of OpenTelemetry.Resources.ProcessRuntime ([#749](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/749))

### Bug Fixes

* Use 1.20.1 of OpenTelemetry ([#749](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/749))
  * Fixed `SuppressInstrumentationScope` reference counts leaking between
    inherited asynchronous execution contexts.
    ([#7803](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7803))
  * Fixed a `SuppressInstrumentationScope.Enter()` reference count never being
    released when the `Activity` it was entered for is not recorded, which caused
    all subsequent telemetry in that execution context to be suppressed.
    ([#7966](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7966))
  * Fixed `ResourceBuilder.CreateDefault` ignoring `OTEL_RESOURCE_ATTRIBUTES`
    and `OTEL_SERVICE_NAME` environment variables when the host
    `IConfiguration` does not contain those settings.
    ([#7855](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7855))
  * Fixed a race that could incorrectly route a concurrent metric measurement to
    the overflow point when its tag set was published as the cardinality limit was
    reached.
    ([#7804](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7804))
  * Fixed a possible race condition on ARM64 when multiple threads record the
    first measurement with no tags, or the first overflow measurement, that could
    cause the measurement to be recorded incorrectly.
    ([#7951](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7951))
  * Fixed a race condition between recording a measurement and collecting a
    histogram with delta temporality that could cause an empty data point
    (with a count of zero) to be exported in the next collection cycle.
    ([#7923](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7923))
  * Fixed delta double counters losing subsequent measurements after a non-finite
    or large value and idle metric points with a `NaN` value failing to be reclaimed.
    ([#7963](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7963))
  * Fixed `ObservableCounter` and `ObservableUpDownCounter` overflow points
    reporting only the last observation instead of the sum for each collection.
    ([#7985](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7985))
  * Fixed slow metric recording when distinct wide tag values, such as `long` or
    `Guid`, share the same built-in hash code.
    ([#7979](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7979))
  * Fixed the `MeterProvider` and its `IServiceProvider` being kept alive after
    the host is disposed when using `Microsoft.Extensions.Diagnostics` versions
    prior to 9.0, which never dispose their `MetricsSubscriptionManager` (and its
    underlying `MeterListener`).
    ([#7924](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7924))
  * Fixed `LogRecord.CategoryName` resetting the current `Logger`'s `Version`
    to `null` when set to a new value.
    ([#7727](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7727))
  * Fixed `LogRecord`s being returned to the shared pool while still queued for
    export when an exporter stops enumerating a single-item or array
    `Batch<LogRecord>` early which could cause a `BatchLogRecordExportProcessor`
    on the same provider to export missing or incorrect data.
    ([#7965](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7965))
  * Fixed pooled log records retaining completed log data until reused.
    ([#7978](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7978))
  * Fixed replaced log attributes being exported together with their original
    values when buffering or updating `LogRecord.State`.
    ([#7987](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7987))
  * Fixed default HTTP client log filtering when registering the OTLP log exporter
    through `OpenTelemetryLoggerOptions`.
    ([#7959](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7959))
  * Fixed self-diagnostics preamble redaction of quoted or encoded PEM material
    and prefixed JWTs.
    ([#7955](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7955))
  * Fixed legacy self-diagnostics logging terminating the process when the log
    file is truncated or the log volume runs out of space.
    ([#7956](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7956))
* Use 1.20.1 of OpenTelemetry.Api ([#749](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/749))
  * Fixed `TracerProvider.GetTracer` caching a new tracer for each call with equal
    array-valued scope tags.
    ([#7960](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7960))
* Use 1.20.1 of OpenTelemetry.Exporter.OpenTelemetryProtocol ([#749](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/749))
  * Fixed informational HTTP client logs not being suppressed by default when the
    OTLP log exporter is registered using `OpenTelemetryLoggerOptions.AddOtlpExporter`.
    ([#7959](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7959))
  * Fixed log records being dropped when using `OtlpExportProtocol.HttpProtobuf`
    with `IHttpClientFactory` integration if the first export of logs happens
    while the `IServiceProvider` is being disposed. The exporter now falls back
    to the default `HttpClient` instead of failing the export.
    ([#7916](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7916))
  * Fixed attributes whose value is converted with `ToString()` (for example
    enums, `Uri` or `StringValues`) being dropped as unsupported, and for metric
    data points omitted from every later export, when the export buffer had to
    be resized while the attribute was being written.
    ([#7973](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7973))
  * Fixed early metric collections permanently omitting resource attributes from
    subsequent exports while the `MeterProvider` is being built.
    ([#7984](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7984))
  * Fixed inline certificate or private key material being included in OTLP
    diagnostic events and exceptions when supplied instead of a file path.
    ([#7981](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7981))
  * Avoid logging malformed HTTP request headers in the exporter's diagnostic log.
    ([#7858](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7858))
  * Fixed reading the body of a failed export response for the exporter's
    diagnostic log not being bounded by the export timeout.
    ([#7970](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7970))
  * Fixed the body of a failed export response never being written to the
    exporter's diagnostic log when running on .NET Framework.
    ([#7970](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7970))
* Use 1.20.1 of OpenTelemetry.Instrumentation.AspNet ([#749](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/749))
  * Fixed the messages of unhandled exceptions being exported as the span status
    description. Exception messages are now only exported if the `RecordException`
    option is enabled.
    ([#5432](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5432))
* Use 1.20.1 of OpenTelemetry.Instrumentation.AspNetCore ([#749](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/749))
  * Fixed `error.type` not being set to the response status code on server spans
    and on the `http.server.request.duration` metric when a request completes
    with a 5xx status code without an unhandled exception. For ASP.NET Core 8.0-10.0
    the metric is only fixed when the `MeterProvider` is registered with the
    application's service collection.
    ([#5458](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5458))
* Use 1.20.1 of OpenTelemetry.Instrumentation.AWSLambda ([#749](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/749))
  * Fixed multiple invocations that start concurrently in a new execution
    environment being recorded as `faas.coldstart` as `true`.
    ([#5433](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5433))
  * Fix baggage extracted from the incoming event not being applied to
    `Baggage.Current`.
    ([#5479](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5479))
* Use 1.20.1-beta.1 of OpenTelemetry.Instrumentation.EntityFrameworkCore ([#749](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/749))
  * Fixed spans from instrumented ADO.NET providers (for example Npgsql or
    SqlClient) being dropped when `Filter` excludes a command or throws. The
    filtered-out activity is now stopped so that it no longer remains the
    current, non-recorded parent while the command executes.
    ([#5481](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5481))
  * Fixed exception messages being exported as the span status description.
    The `error.type` attribute is now set to the type of the exception instead.
    ([#5447](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5447))
  * Fixed query sanitization so that backslash-escaped quotes (`'a\'b'`) in
    MySQL/MariaDB string literals and PostgreSQL dollar-quoted strings
    (`$$...$$`) are correctly redacted.
    ([#4986](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/4986))
  * Fixed query sanitization so that MySQL/MariaDB double-quoted string
    literals (`"..."`, valid when `ANSI_QUOTES` is disabled) are correctly
    redacted.
    ([#4986](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/4986))
  * Fixed query sanitization so that literals are no longer left unsanitized in
    `db.statement`, `db.query.text` and `db.query.summary` after a quote
    inside a quoted identifier or inside an array in a `FROM` clause.
    ([#5447](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5447))
  * Fixed query sanitization of nested block comments, PostgreSQL escape strings
    (`E'...'`), Oracle alternative quoting (`q'[...]'`), MySQL/MariaDB `#`
    comments, and of MySQL/MariaDB double-quoted strings, quoted identifiers and
    dollar-quoted strings inside `IN (...)` lists.
    ([#5447](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5447))
  * Fixed query sanitization so that the whole of a quoted login or user name
    (for example `CREATE LOGIN [COMPANY\name]`) is redacted.
    ([#5447](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5447))
  * Fixed `db.query.summary` so that a delimited identifier containing an escaped
    closing bracket, such as `[Tab]]le]`, is captured whole instead of being
    truncated at the escape.
    ([#5237](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5237))
  * Fixed `db.query.summary` treating a word which only differs from a keyword
    by its first character (for example `Xrom`) as that keyword.
    ([#5447](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5447))
  * Fixed the cache of parsed data sources growing without bound when many
    distinct data sources are used.
    ([#5447](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5447))
* Use 1.20.1 of OpenTelemetry.Instrumentation.Http ([#749](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/749))
  * Fixed an issue where the `HttpClient` instrumentation injected context on
    .NET 8.0+ for a suppressed request that no listener sampled. The
    `SuppressDownstreamInstrumentation` options of the gRPC client and WCF
    instrumentations benefit from this fix.
    ([#5509](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5509))
* Use 1.20.1-beta.1 of OpenTelemetry.Instrumentation.Quartz ([#749](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/749))
  * Fixed failed jobs exporting the exception message as the span status description.
    The message is now only recorded when `RecordException` is enabled.
    ([#5449](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5449))
* Use 1.20.1 of OpenTelemetry.Instrumentation.SqlClient ([#749](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/749))
  * Fixed `db.client.operation.duration` metrics on .NET having different
    attributes depending on whether the command was sampled. When not sampled,
    the `db.operation.name` and `db.query.summary` attributes were missing for
    stored procedures, and the `error.type` and `db.response.status_code`
    attributes were missing for commands which failed.
    ([#5471](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5471))
  * Fixed `db.client.operation.duration` metrics on .NET Framework not including
    the `db.namespace`, `server.address` and `server.port` attributes for commands
    which are not sampled.
    ([#5471](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5471))
  * Fixed .NET Framework `db.client.operation.duration` metrics not being
    recorded when only metrics are enabled and another `ActivityListener` samples
    the command's activity.
    ([#5447](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5447))
  * Fixed exception messages being exported as the span status description on .NET.
    The message is still recorded when `RecordException` is enabled.
    ([#5447](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5447))
  * Fixed query sanitization so that literals are no longer left unsanitized in
    `db.statement`, `db.query.text` and `db.query.summary` after a quote
    inside a quoted identifier or inside an array in a `FROM` clause.
    ([#5447](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5447))
  * Fixed query sanitization of nested block comments, PostgreSQL escape strings
    (`E'...'`), Oracle alternative quoting (`q'[...]'`), MySQL/MariaDB `#`
    comments, and of MySQL/MariaDB double-quoted strings, quoted identifiers and
    dollar-quoted strings inside `IN (...)` lists.
    ([#5447](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5447))
  * Fixed query sanitization so that the whole of a quoted login or user name
    (for example `CREATE LOGIN [COMPANY\name]`) is redacted.
    ([#5447](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5447))
  * Fixed `db.query.summary` so that a delimited identifier containing an escaped
    closing bracket, such as `[Tab]]le]`, is captured whole instead of being
    truncated at the escape.
    ([#5237](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5237))
  * Fixed `db.query.summary` treating a word which only differs from a keyword
    by its first character (for example `Xrom`) as that keyword.
    ([#5447](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5447))
  * Fixed the cache of parsed data sources growing without bound when many
    distinct data sources are used.
    ([#5447](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5447))
* Use 1.20.1-beta.1 of OpenTelemetry.Instrumentation.Wcf ([#749](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/749))
  * Fixed an issue where synchronous exceptions from async WCF client requests
    could leave activities running and downstream instrumentation suppressed.
    ([#5402](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5402))
  * Fixed outgoing one-way duplex calls being reported as timed-out errors
    instead of completing telemetry when the send succeeds.
    ([#5505](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5505))
  * Prevented multiple server message inspectors from being added to the
    same WCF endpoint.
    ([#5506](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5506))
  * Fixed server spans for incoming requests without trace context so that they
    start a new trace instead of using `Activity.Current` as their parent.
    ([#5646](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5646))
* Use 1.20.1-beta.1 of OpenTelemetry.Resources.Container ([#749](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/749))
  * Fixed `container.id` being reported for processes that are not running in a
    container on hosts that use systemd.
    ([#5454](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5454))

## 1.13.0

### New features

* Use 1.19.1 of OpenTelemetry ([#703](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/703))
  * Added Schema URL to internally created `Resource` instances.
    ([#7726](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7726))
  * Reduced allocations when formatting self-diagnostics events with up to
    three parameters.
    ([#7730](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7730))
  * Added `AlwaysRecordSampler`.
    ([#7695](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7695))
  * Improved wildcard source/meter name matching to avoid excessive matching
    time at runtime.
    ([#7760](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7760))
* Use 1.19.1 of OpenTelemetry.Api ([#703](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/703))
  * Reduced allocations when creating log record attributes from an array.
    ([#7699](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7699))
  * Reduced allocations when setting baggage through the `params` overload.
    ([#7697](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7697))
  * Reduced allocations when constructing `SpanAttributes` from an array.
    ([#7698](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7698))
* Use 1.19.1 of OpenTelemetry.Exporter.OpenTelemetryProtocol ([#703](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/703))
  * Extended key/value list attribute serialization to cover additional
    dictionary shapes (`IEnumerable<KeyValuePair<string, string?>>` and
    `IDictionary`). These attributes will be serialized as nested OTLP
    `kvlist` values.
    ([#7679](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7679))
* Use 1.19.1 of OpenTelemetry.Extensions.Hosting ([#703](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/703))
  * Added an `AddOpenTelemetry` extension method for `IHostApplicationBuilder`.
    It registers the OpenTelemetry SDK services and additionally seeds
    `service.name` from `IHostEnvironment.ApplicationName` and
    `deployment.environment.name` from `IHostEnvironment.EnvironmentName` as
    low-priority resource defaults. It also registers the host's live
    configuration into DI so that extensions receiving only
    `IServiceCollection` can contribute configuration sources during setup.
    ([#7723](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7723))
* Use 1.19.0 of OpenTelemetry.Instrumentation.AspNetCore ([#703](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/703))
* Use 1.19.1 of OpenTelemetry.Instrumentation.AWS ([#703](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/703))
* Use 1.19.1 of OpenTelemetry.Instrumentation.AWSLambda ([#703](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/703))
  * The `faas.trigger` span attribute is now set to `pubsub` for functions
    triggered by SQS or SNS events, instead of `other`.
    ([#5146](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5146))
  * Added `AWSLambdaInstrumentationOptions.EnrichWithInput`, an action invoked
    with the invocation `Activity`, the function input and the
    `ILambdaContext`. This allows a function to describe a trigger the
    instrumentation does not classify itself, such as setting `faas.trigger`
    and the `faas.document.*` attributes for an Amazon S3 or Amazon DynamoDB
    event.
    ([#5180](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5180))
* Use 1.0.0-beta.10 of OpenTelemetry.Instrumentation.Cassandra ([#703](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/703))
* Use 1.19.1-beta.1 of OpenTelemetry.Instrumentation.ElasticsearchClient ([#703](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/703))
* Use 1.19.0-beta.1 of OpenTelemetry.Instrumentation.EntityFrameworkCore ([#703](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/703))
* Use 1.19.1-beta.1 of OpenTelemetry.Instrumentation.GrpcNetClient ([#703](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/703))
* Use 1.19.0-beta.1 of OpenTelemetry.Instrumentation.Hangfire ([#703](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/703))
* Use 1.19.0 of OpenTelemetry.Instrumentation.Http ([#703](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/703))
* Use 1.19.0-rc.1 of OpenTelemetry.Instrumentation.Process ([#703](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/703))
* Use 1.19.0-beta.1 of OpenTelemetry.Instrumentation.Quartz ([#703](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/703))
* Use 1.19.0 of OpenTelemetry.Instrumentation.Runtime ([#703](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/703))
* Use 1.19.1-beta.1 of OpenTelemetry.Instrumentation.Wcf ([#703](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/703))
* Use 1.19.1-beta.1 of OpenTelemetry.Resources.Container ([#703](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/703))
  * Added the `container.runtime.name` attribute, detected from the Docker
    (`/.dockerenv`) or Podman (`/run/.containerenv`) marker files.
    ([#5144](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5144))
  * Updated Semantic Conventions version to
    [v1.44.0](https://github.com/open-telemetry/semantic-conventions/blob/v1.44.0).
    ([#5240](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5240))
* Use 1.19.1-beta.1 of OpenTelemetry.Resources.Host ([#703](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/703))
  * Added the `host.ip` and `host.mac` resource attributes, emitted when the
    `OTEL_DOTNET_EXPERIMENTAL_HOST_RESOURCE_ENABLE_NETWORK_ADDRESSES`
    environment variable is set to `true`.
    ([#5172](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5172))
  * Updated Semantic Conventions version to
    [v1.44.0](https://github.com/open-telemetry/semantic-conventions/blob/v1.44.0/docs/resource/host.md).
    ([#5172](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5172))
* Use 1.19.1-beta.1 of OpenTelemetry.Resources.OperatingSystem ([#703](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/703))
  * Updated Semantic Conventions version to
    [v1.44.0](https://github.com/open-telemetry/semantic-conventions/blob/v1.44.0).
    ([#5240](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5240))
* Use 1.19.1-rc.1 of OpenTelemetry.Resources.Process ([#703](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/703))
  * Updated Semantic Conventions version to
    [v1.44.0](https://github.com/open-telemetry/semantic-conventions/blob/v1.44.0).
    ([#5240](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5240))
* Use 1.19.1-beta.1 of OpenTelemetry.Resources.ProcessRuntime ([#703](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/703))
  * Updated Semantic Conventions version to
    [v1.44.0](https://github.com/open-telemetry/semantic-conventions/blob/v1.44.0).
    ([#5240](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5240))

### Bug Fixes

* Use 1.19.1 of OpenTelemetry ([#703](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/703))
  * Fixed `CircularBufferBuckets` so the first delta histogram insertion after a
    reset does not result in an unnecessary scale reduction.
    ([#7749](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7749))
  * Fixed lazy logger provider builds after a failure from reusing partially
    initialized provider state.
    ([#7761](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7761))
  * Fixed `NotSupportedException` thrown when building a `TracerProvider` or
    `MeterProvider` with a large number of wildcard source/meter patterns on
    `net8.0`, and a related   `OutOfMemoryException` that could occur when many
    such providers were built over the lifetime of a process.
    ([#7788](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7788))
* Use 1.19.1 of OpenTelemetry.Api ([#703](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/703))
  * Fixed parsing of an inbound `tracestate` header whose member value trimmed
    to an empty value that previously threw an `IndexOutOfRangeException`
    internally and could silently truncate the tracestate.
    ([#7756](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7756))
* Use 1.19.1 of OpenTelemetry.Exporter.OpenTelemetryProtocol ([#703](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/703))
  * If an exception is thrown when serializing an attribute, the attribute
    will now be dropped instead of failing the whole export.
    ([#7688](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7688))
  * Disabled the `HttpClientFactory` integration on browser WebAssembly (e.g.
    Blazor) environments to avoid stalled export requests when async HTTP
    handlers are used.
    ([#7709](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7709))
  * Fixed CA certificate loading (e.g. using `OTEL_EXPORTER_OTLP_CERTIFICATE`)
    for PEM-encoded certificates that only contain a public key.
    ([#7693](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7693))
  * Prevented oversized metric metadata from being cached when it cannot fit
    within the configured request size.
    ([#7752](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7752))
* Use 1.19.0 of OpenTelemetry.Instrumentation.AspNet ([#703](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/703))
  * Fixed incorrect `http.server.request.duration` metric values for requests
    that cross between IIS native and managed modules.
    ([#5206](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5206))
* Use 1.19.0-beta.1 of OpenTelemetry.Instrumentation.Owin ([#703](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/703))
  * Fixed an `Activity` leak if an exception was thrown during initial request
    processing.
    ([#5208](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5208))
* Use 1.19.0 of OpenTelemetry.Instrumentation.SqlClient ([#703](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/703))
  * Fixed .NET Framework `db.client.operation.duration` metrics to
    consistently include the `db.query.summary` attribute, regardless of
    sampling decision, preventing the same query from being split across
    inconsistent metric series.
    ([#5209](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5209))
  * Fixed .NET Framework command correlation for
    `db.client.operation.duration` metrics when command execution overlaps,
    or only metrics are being recorded.
    ([#5209](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5209))
* Use 1.19.0-beta.1 of OpenTelemetry.Instrumentation.StackExchangeRedis ([#703](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/703))
  * Fixed a race condition that could orphan a `ProfilingSession` when
    instantiated for the same trace concurrently.
    ([#5117](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5117))
  * Fixed `SetVerboseDatabaseStatements` losing the script text for
    `EVAL`/`EVALSHA` commands with StackExchange.Redis 3.2.0+.
    ([#5223](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5223))

## 1.12.0

### BREAKING CHANGES

* Use 1.18.0 of OpenTelemetry.Exporter.OpenTelemetryProtocol ([#673](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/673))
  * **Breaking:** The maximum size of a single export request is now 64 MiB by
    default instead of 128 MiB to conform with the OpenTelemetry specification.
    Raise the value of the `OtlpExporterOptions.MaxRequestSizeBytes` property to
    increase the capacity.
    ([#7584](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7584))

### New features

* Use 1.18.0 of OpenTelemetry ([#673](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/673))
  * Added the `otel.sdk.processor.log.processed` SDK self-observability metric.
    ([#7486](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7486))
  * Added the `otel.sdk.processor.span.processed` SDK self-observability metric.
    ([#7598](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7598))
  * `CircularBufferBuckets.Copy` optimized to use bulk array copies.
    ([#7670](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7670))
* Use 1.18.0 of OpenTelemetry.Api ([#673](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/673))
  * Avoid formatting exceptions and creating exception attributes when
    `RecordException` is called on a span that is not recorded.
    ([#7669](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7669))
* Use 1.18.0 of OpenTelemetry.Exporter.OpenTelemetryProtocol ([#673](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/673))
  * Added support for serializing attribute values that are key/value lists
    (`IEnumerable<KeyValuePair<string, object?>>`) as nested OTLP `kvlist` values.
    Nesting is limited to a maximum recursion depth of 3; deeper values fall back
    to their string representation.
    ([#7015](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7015))
  * A server-supplied throttle delay (OTLP/gRPC `RetryInfo.retry_delay` or
    OTLP/HTTP `Retry-After`) is now clamped to a minimum of 100 milliseconds.
    ([#7583](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7583))
  * Added `OtlpExporterOptions.MaxResponseSizeBytes` to configure the maximum size
    of a response the exporter will accept, as required by the OpenTelemetry
    specification. The default is the recommended 4 MiB. A response exceeding the
    limit is discarded and treated as a non-retryable failure.
    ([#7583](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7583))
  * Improved OTLP log attribute serialization performance by avoiding unnecessary
    boxing.
    ([#7645](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7645))
  * Improved OTLP histogram serialization performance by avoiding a redundant
    scan of explicit bucket bounds.
    ([#7647](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7647))
  * The OTLP exporter will now export logger version if it was specified. Log
    records are grouped into `ScopeLogs` by logger name and version, so loggers
    sharing a name but reporting different versions are exported as separate
    scopes.
    ([#7636](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7636))
  * Improved OTLP/gRPC response status handling performance by avoiding
    unnecessary header enumeration on .NET 8+.
    ([#7659](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7659))
  * Added `OtlpExporterOptions.MaxRequestSizeBytes` to configure the OTLP request
    size limit, as required by the OpenTelemetry specification. The default is
    the recommended 64 MiB. A batch whose serialized payload exceeds the limit is
    not sent and is dropped in its entirety. The maximum supported value is
    256 MiB.
    ([#7584](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7584))
* Use 1.18.0 of OpenTelemetry.Extensions.Hosting ([#673](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/673))
  * Add a new `ITelemetryHostInitializer` interface for applications that do not
    support hosted services, such as Blazor, to use to manually initialize the
    OpenTelemetry SDK as part of application startup.
    ([#7641](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7641))
* Use 1.18.0 of OpenTelemetry.Instrumentation.AspNetCore ([#673](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/673))
* Use 1.18.0 of OpenTelemetry.Instrumentation.AWS ([#673](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/673))
* Use 1.18.0 of OpenTelemetry.Instrumentation.AWSLambda ([#673](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/673))
  * Query string values in the `url.query` and `http.target` span attributes are
    now redacted by default for HTTP triggered functions, consistent with the
    other OpenTelemetry HTTP instrumentations. Redaction can be disabled by
    setting the `OTEL_DOTNET_EXPERIMENTAL_AWS_LAMBDA_DISABLE_URL_QUERY_REDACTION`
    environment variable to `true`.
    ([#4859](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/4859))
* Use 1.0.0-beta.9 of OpenTelemetry.Instrumentation.Cassandra ([#673](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/673))
* Use 1.18.0-beta.1 of OpenTelemetry.Instrumentation.ElasticsearchClient ([#673](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/673))
* Use 1.18.0-beta.1 of OpenTelemetry.Instrumentation.GrpcNetClient ([#673](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/673))
* Use 1.18.0-beta.1 of OpenTelemetry.Instrumentation.Hangfire ([#673](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/673))
* Use 1.18.0-beta.1 of OpenTelemetry.Instrumentation.Owin ([#673](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/673))
  * Skip unnecessary OWIN processing when tracing is not enabled.
    ([#4919](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/4919))
* Use 1.18.0-rc.1 of OpenTelemetry.Instrumentation.Process ([#673](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/673))
* Use 1.18.0-beta.1 of OpenTelemetry.Instrumentation.Quartz ([#673](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/673))
* Use 1.18.0 of OpenTelemetry.Instrumentation.Runtime ([#673](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/673))
  * Use a direct call for the GC pause duration metric, instead of reflection,
    to improve trimming and NativeAOT compatibility.
    ([#4904](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/4904))
* Use 1.18.0 of OpenTelemetry.Instrumentation.SqlClient ([#673](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/673))
  * Updated Semantic Conventions version to
    [v1.44.0](https://github.com/open-telemetry/semantic-conventions/blob/v1.44.0/docs/db/sql-server.md).
    ([#4625](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/4625))
  * Add the `db.response.returned_rows` attribute to the spans for commands
    executed with `ExecuteNonQuery()` or `ExecuteScalar()` when the
    `OTEL_DOTNET_EXPERIMENTAL_SQLCLIENT_ENABLE_RECORD_RETURNED_ROWS` environment
    variable is set to `true`. The value is derived from the SqlClient
    connection statistics. Not supported on .NET Framework.
    ([#4625](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/4625))
* Use 1.18.0-beta.1 of OpenTelemetry.Instrumentation.Wcf ([#673](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/673))
* Use 1.18.0-beta.1 of OpenTelemetry.Resources.Container ([#673](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/673))
* Use 1.18.0-beta.1 of OpenTelemetry.Resources.Host ([#673](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/673))
* Use 1.18.0-beta.1 of OpenTelemetry.Resources.OperatingSystem ([#673](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/673))
* Use 1.18.0-rc.1 of OpenTelemetry.Resources.Process ([#673](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/673))
* Use 1.18.0-beta.1 of OpenTelemetry.Resources.ProcessRuntime ([#673](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/673))

### Bug Fixes

* Use 1.18.0 of OpenTelemetry ([#673](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/673))
  * Fixed self-diagnostics log lines being silently dropped when an event message
    or parameter contained enough 3-byte UTF-8 characters to overflow the internal
    buffer estimate. Such content is now truncated.
    ([#7543](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7543))
  * Fixed activity creation throwing when multiple tracer providers return a
    sampler attribute with the same key.
    ([#7558](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7558))
  * `BatchActivityExportProcessor` and `SimpleActivityExportProcessor` no longer
    forward spans to the exporter once `Shutdown` has been called, and
    `BatchActivityExportProcessor.Shutdown` now waits for in-flight `OnEnd` calls
    to finish enqueueing before flushing.
    ([#7598](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7598))
  * Fix logger, meter and tracer providers leaking background threads if an
    exception is thrown by their constructor after resource creation.
    ([#7615](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7615))
  * Restored configured `MaxScale` after delta exponential histogram collection.
    ([#7671](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7671))
* Use 1.18.0 of OpenTelemetry.Exporter.OpenTelemetryProtocol ([#673](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/673))
  * Fixed `UseOtlpExporter` to respect options configured through
    `services.Configure<OtlpExporterOptions>(...)`.
    ([#7540](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7540))
  * Clamped the server-supplied OTLP/gRPC retry delay (`RetryInfo.retry_delay`)
    to a non-negative value. A negative delay previously caused the telemetry
    batch to be dropped.
    ([#7544](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7544))
  * Fixed serialization failures leaving failed trace, metric, and log batches in
    the serializer's per-thread state. For logs, this also leaked pooled instances.
    ([#7579](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7579))
  * Fixed the persistent-storage retry thread terminating permanently on an
    unexpected exception, which silently disabled `disk` retry for the remaining
    process lifetime while stored telemetry continued to accumulate and then
    expire.
    ([#7597](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7597))
  * Fixed the OTLP exporter from retrying certain non-transient HTTP failures.
    ([#7600](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7600))
  * Fixed persistent storage allowing a blob write to exceed the configured
    maximum storage size.
    ([#7646](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7646))
* Use 1.18.0 of OpenTelemetry.Instrumentation.AspNet ([#673](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/673))
  * Fixed duplicate `http.server.request.duration` metric recording for requests
    that end with an unhandled exception while tracing is disabled.
    ([#4902](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/4902))
* Use 1.18.0-beta.1 of OpenTelemetry.Instrumentation.EntityFrameworkCore ([#673](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/673))
  * Fixed query sanitization so that a `)` inside a value or a comment in an
    `IN (...)` clause no longer causes the values which follow it to be left
    unsanitized.
    ([#4929](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/4929))
  * Fixed query sanitization so that literals are still redacted after the
    `db.query.summary` length limit is reached.
    ([#4929](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/4929))
  * Handle `CommandCanceled` to properly stop the `Activity`.
    ([#5015](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5015))
* Use 1.18.0 of OpenTelemetry.Instrumentation.Http ([#673](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/673))
  * Fixed duplicate `traceparent` header injection when only propagation is
    enabled and a filtered request is redirected on .NET Framework.
    ([#4917](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/4917))
  * Preserve the original request start timestamp when recording
    `http.client.request.duration` for asynchronous .NET Framework
    `HttpWebRequest` calls.
    ([#5000](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/5000))
* Use 1.18.0 of OpenTelemetry.Instrumentation.SqlClient ([#673](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/673))
  * Fixed query sanitization so that a `)` inside a value or a comment in an
    `IN (...)` clause no longer causes the values which follow it to be left
    unsanitized.
    ([#4929](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/4929))
  * Fixed query sanitization so that literals are still redacted after the
    `db.query.summary` length limit is reached.
    ([#4929](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/4929))
  * Fixed the `db.client.operation.duration` metric reporting an incorrect
    duration for commands which are not recorded as spans.
    ([#4625](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/4625))
* Use 1.18.0-beta.1 of OpenTelemetry.Instrumentation.StackExchangeRedis ([#673](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/673))
  * Validate `FlushInterval` to prevent out-of-range values and zero-interval
    spin loops.
    ([#4860](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/4860))
  * Fixed exceptions thrown from a user-supplied `Enrich` callback preventing
    the `Activity` from being stopped.
    ([#4900](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/4900))
  * Fixed exceptions thrown by Redis profiler callbacks after instrumentation
    is disposed.
    ([#4905](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/4905))
  * Fixed `Baggage.Current` being empty in samplers, processors and the
    `Filter` and `Enrich` callbacks for Redis command activities.
    ([#4927](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/4927))
  * Fixed the Redis command drain thread inheriting the execution context of
    the thread that created the instrumentation, which leaked that context's
    baggage onto every Redis command activity.
    ([#4927](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/4927))

## 1.11.0

### New features

* Use 1.17.0 of OpenTelemetry ([#629](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/629))
  * The library is now marked as trim and native AOT compatible.
    ([#7441](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7441))
  * Add support for a schema URL on `Resource` instances.
    ([#7472](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7472))
  * Add the `ExcludedTagKeys` property to `MetricStreamConfiguration` to support
    excluding specific tag keys from metric streams.
    ([#7373](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7373))
  * Add a verbose `OpenTelemetry-Sdk` self-diagnostics event that is emitted when
    an activity is dropped because its local (in-process) parent is not recorded.
    ([#7427](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7427))
  * Replace the vendored copy of `EnvironmentVariablesConfigurationProvider` with
    a direct dependency on the `Microsoft.Extensions.Configuration.EnvironmentVariables`
    package. As a result, this distribution no longer references that package
    explicitly, as it is now provided transitively by OpenTelemetry.
    ([#7146](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7146))
* Use 1.17.0 of OpenTelemetry.Api ([#629](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/629))
  * The library is now marked as trim and native AOT compatible.
    ([#7441](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7441))
* Use 1.17.0 of OpenTelemetry.Exporter.OpenTelemetryProtocol ([#629](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/629))
  * The library is now marked as trim and native AOT compatible.
    ([#7441](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7441))
  * The `Resource` schema URL is now exported on the OTLP `ResourceSpans`,
    `ResourceMetrics`, and `ResourceLogs` messages.
    ([#7472](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7472))
  * Cache pre-serialized metric metadata (`Name`, `Description`, and `Unit`) to
    avoid re-encoding it on every OTLP metric export.
    ([#7307](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7307))
* Use 1.17.0 of OpenTelemetry.Extensions.Hosting ([#629](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/629))
  * The library is now marked as trim and native AOT compatible.
    ([#7441](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7441))
* Use 1.17.0 of OpenTelemetry.Instrumentation.AspNet ([#629](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/629))
* Use 1.17.0 of OpenTelemetry.Instrumentation.AspNetCore ([#629](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/629))
* Use 1.17.0 of OpenTelemetry.Instrumentation.AWS ([#629](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/629))
  * The `cloud.region` attribute is now emitted on AWS SDK client spans for all
    `SemanticConventionVersion` values.
    ([#4770](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/4770))
* Use 1.17.0 of OpenTelemetry.Instrumentation.AWSLambda ([#629](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/629))
  * Add the schema URL to the resource detector.
    ([#4775](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/4775))
* Use 1.0.0-beta.8 of OpenTelemetry.Instrumentation.Cassandra ([#629](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/629))
* Use 1.17.0-beta.1 of OpenTelemetry.Instrumentation.ElasticsearchClient ([#629](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/629))
* Use 1.17.0-beta.1 of OpenTelemetry.Instrumentation.EntityFrameworkCore ([#629](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/629))
* Use 1.17.0-beta.1 of OpenTelemetry.Instrumentation.GrpcNetClient ([#629](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/629))
* Use 1.17.0-beta.1 of OpenTelemetry.Instrumentation.Hangfire ([#629](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/629))
* Use 1.17.0 of OpenTelemetry.Instrumentation.Http ([#629](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/629))
* Use 1.17.0-beta.1 of OpenTelemetry.Instrumentation.Owin ([#629](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/629))
* Use 1.17.0-rc.1 of OpenTelemetry.Instrumentation.Process ([#629](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/629))
* Use 1.17.0-beta.1 of OpenTelemetry.Instrumentation.Quartz ([#629](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/629))
* Use 1.17.0 of OpenTelemetry.Instrumentation.Runtime ([#629](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/629))
* Use 1.17.0 of OpenTelemetry.Instrumentation.SqlClient ([#629](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/629))
* Use 1.17.0-beta.1 of OpenTelemetry.Instrumentation.StackExchangeRedis ([#629](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/629))
* Use 1.17.0-beta.1 of OpenTelemetry.Instrumentation.Wcf ([#629](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/629))
* Use 1.17.0-beta.1 of OpenTelemetry.Resources.Container ([#629](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/629))
  * Add the schema URL to the resource detector.
    ([#4775](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/4775))
* Use 1.17.0-beta.1 of OpenTelemetry.Resources.Host ([#629](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/629))
  * Add the schema URL to the resource detector.
    ([#4775](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/4775))
* Use 1.17.0-beta.1 of OpenTelemetry.Resources.OperatingSystem ([#629](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/629))
  * Add the schema URL to the resource detector.
    ([#4775](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/4775))
* Use 1.17.0-rc.1 of OpenTelemetry.Resources.Process ([#629](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/629))
  * Add the schema URL to the resource detector.
    ([#4775](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/4775))
* Use 1.17.0-beta.1 of OpenTelemetry.Resources.ProcessRuntime ([#629](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/629))
  * Add the schema URL to the resource detector.
    ([#4775](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/4775))

### Bug Fixes

* Use 1.17.0 of OpenTelemetry ([#629](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/629))
  * Fixed a metric point reclaim data race on Arm CPU architectures.
    ([#7401](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7401))
  * Fixed a metric storage leak that occurred when meters and instruments were
    repeatedly created and disposed.
    ([#7466](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7466))
* Use 1.17.0 of OpenTelemetry.Api ([#629](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/629))
  * Fixed `TraceContextPropagator` to normalize empty `tracestate` header values
    to `null` when extracting trace context.
    ([#7407](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7407),
    [#7433](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7433))
  * Updated `tracestate` key validation to comply with the W3C Trace Context
    Level 2 grammar.
    ([#7469](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7469))
* Use 1.17.0 of OpenTelemetry.Exporter.OpenTelemetryProtocol ([#629](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/629))
  * Fixed `OtlpLogExporter` so `OtlpExporterOptions.ExportProcessorType` and
    `OtlpExporterOptions.BatchExportProcessorOptions` are respected when
    `LogRecordExportProcessorOptions` are not configured.
    ([#7399](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7399))
  * Fixed the OTLP exporter dropping retryable data instead of saving it to disk
    when persistent storage retry is enabled and an export exceeds the configured
    timeout.
    ([#7447](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7447))
  * Fixed the OTLP/HTTP exporter silently dropping data, and the OTLP/gRPC
    exporter logging incorrectly, when an export timed out.
    ([#7455](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7455))
* Use 1.17.0-rc.1 of OpenTelemetry.Resources.Process ([#629](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/629))
  * Fixed `process.creation.time` not being emitted as UTC.
    ([#4775](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/4775))

## 1.10.1

### Bug Fixes

* Use 1.16.0-beta.2 of OpenTelemetry.Instrumentation.Hangfire ([#614](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/614))
  * Fixed `NullReferenceException` in the metrics filter when a job's definition
    cannot be resolved.
    ([#4713](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/4713))
* Use 1.16.0-beta.2 of OpenTelemetry.Resources.Host ([#614](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/614))
  * Specify full path for `ioreg` command on macOS.
    ([#4760](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/4760))

## 1.10.0

### BREAKING CHANGES

* Use 1.16.0-rc.1 of OpenTelemetry.Instrumentation.Process ([#606](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/606))
  * Update to version 1.42.0 of the Semantic Conventions, renaming the
    `process.cpu.state` attribute on the `process.cpu.time` metric to `cpu.mode`.
    ([#4602](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/4602))

### New features

* Use 1.16.0-rc.1 of OpenTelemetry.Instrumentation.Process ([#606](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/606))
  * Add the `process.uptime` metric, the `process.windows.handle.count` metric
    (Windows only), and the `process.unix.file_descriptor.count` metric (Linux
    only).
    ([#4602](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/4602))
  * Update to version 1.43.0 of the Semantic Conventions and promote the package
    to a release candidate.
    ([#4675](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/4675))
* Use 1.16.0-rc.1 of OpenTelemetry.Resources.Process ([#606](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/606))
  * Update to version 1.43.0 of the Semantic Conventions and promote the package
    to a release candidate.
    ([#4675](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/4675))
* Use 1.16.0 of OpenTelemetry.Instrumentation.Runtime ([#606](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/606))
* Use 1.0.0-beta.7 of OpenTelemetry.Instrumentation.Cassandra ([#606](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/606))
* Use 1.16.0-beta.1 of OpenTelemetry.Instrumentation.ElasticsearchClient ([#606](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/606))
* Use 1.16.0-beta.1 of OpenTelemetry.Instrumentation.Quartz ([#606](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/606))
* Use 1.16.0-beta.1 of OpenTelemetry.Resources.Container ([#606](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/606))
* Use 1.16.0-beta.1 of OpenTelemetry.Resources.Host ([#606](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/606))
* Use 1.16.0-beta.1 of OpenTelemetry.Resources.OperatingSystem ([#606](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/606))
* Use 1.16.0-beta.1 of OpenTelemetry.Resources.ProcessRuntime ([#606](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/606))

## 1.9.0

### BREAKING CHANGES

* Use 1.16.0 of OpenTelemetry.Instrumentation.AWS ([#591](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/591))
  * Update AWS Semantic Conventions to version 1.40.0.
    ([#4043](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/4043))
* Use 1.16.0-beta.1 of OpenTelemetry.Instrumentation.GrpcNetClient ([#591](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/591))
  * Update to version 1.42.0 of the Semantic Conventions.
    ([#4338](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/4338),
    [#4508](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/4508))
* Use 1.16.0-beta.1 of OpenTelemetry.Instrumentation.Process ([#591](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/591))
  * Remove the `process.cpu.count` metric, which was not aligned with semantic
    conventions. Use the `dotnet.process.cpu.count` metric as a replacement.
    ([#4088](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/4088))

### New features

* Use 1.16.0 of OpenTelemetry.Instrumentation.Http ([#591](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/591))
  * Add instrumentation scope version and schema URL to metrics and traces.
    ([#4082](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/4082))
* Use 1.16.0 of OpenTelemetry.Instrumentation.SqlClient ([#591](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/591))
  * Add native AOT support for .NET 8 and later.
    ([#4062](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/4062))
* Use 1.16.0 of OpenTelemetry.Instrumentation.AspNetCore ([#591](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/591))
  * Avoid duplicative work to add tags to traces when they are already natively
    supported by ASP.NET Core itself (opt-in for ASP.NET Core 10 via an
    `AppContext` switch).
    ([#3993](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/3993))
  * Add the instrumentation schema URL to traces when targeting `netstandard2.0`.
    ([#4066](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/4066))
  * Add support for version 1.41.0 of the Semantic Conventions for RPC/gRPC.
    ([#4370](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/4370))
  * Update to version 1.42.0 of the Semantic Conventions for RPC/gRPC and emit
    the gRPC attributes that were missing when non-default propagators are
    configured.
    ([#4508](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/4508))
* Use 1.16.0 of OpenTelemetry.Instrumentation.AWS ([#591](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/591))
  * Add instrumentation scope version and schema URL to metrics and traces, and
    pass AWS attribute values to created meters as tags.
    ([#4063](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/4063))
  * Capture the SNS `TopicArn` as the `aws.sns.topic.arn` span attribute, add the
    `cloud.region` attribute to all AWS SDK client spans, and add messaging
    attributes for AWS SNS and SQS.
    ([#4043](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/4043))
* Use 1.16.0 of OpenTelemetry.Instrumentation.AWSLambda ([#591](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/591))
  * Add instrumentation scope version and schema URL to traces.
    ([#4063](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/4063))
* Use 1.16.0-beta.1 of OpenTelemetry.Instrumentation.GrpcNetClient ([#591](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/591))
  * Add instrumentation scope version and schema URL to traces.
    ([#4338](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/4338))
  * Set the `error.type` attribute to the gRPC status code name on client spans
    when the call fails.
    ([#4508](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/4508))
* Use 1.16.0-beta.1 of OpenTelemetry.Instrumentation.Process ([#591](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/591))
  * Add instrumentation scope version and schema URL to metrics.
    ([#4088](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/4088))
* Use 1.16.0-beta.1 of OpenTelemetry.Instrumentation.StackExchangeRedis ([#591](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/591))
  * Update the database semantic conventions to align with version 1.42.0 when
    `OTEL_SEMCONV_STABILITY_OPT_IN` is configured for database scenarios.
    ([#4519](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/4519))
* Use 1.16.0-beta.1 of OpenTelemetry.Instrumentation.Wcf ([#591](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/591))
  * Add support for version 1.42.0 of the Semantic Conventions for RPC when
    `OTEL_SEMCONV_STABILITY_OPT_IN` is set to `rpc` or `rpc/dup`, and add the
    instrumentation scope version and schema URL to metrics and traces.
    ([#4377](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/4377))
* Use 1.16.0-beta.1 of OpenTelemetry.Instrumentation.Owin ([#591](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/591))
  * Update to version 1.41.0 of the HTTP Semantic Conventions, and add the
    instrumentation scope version and schema URL to metrics and traces.
    ([#4375](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/4375))

### Bug Fixes

* Use 1.16.0 of OpenTelemetry.Instrumentation.Http ([#591](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/591))
  * Fix enrich methods being called multiple times.
    ([#4018](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/4018))
* Use 1.16.0 of OpenTelemetry.Instrumentation.SqlClient ([#591](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/591))
  * Fix `SqlClientTraceInstrumentationOptions` leaking across multiple tracer
    provider registrations.
    ([#4267](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/4267))
  * Fix SQL query text sanitization for malformed bracketed identifiers in `FROM`
    clauses to avoid leaking following literal values.
    ([#4317](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/4317))
  * Fix SQL query text sanitization performance for malformed `FROM` clauses with
    repeated unterminated bracketed identifiers.
    ([#4339](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/4339))
  * Fix `SqlClientTraceInstrumentationOptions.EnableTraceContextPropagation`
    behavior when `ActivityTraceFlags.RandomTraceId` is present.
    ([#4397](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/4397))
  * Fix `db.query.parameter.<key>` attributes to always emit the value as a
    string.
    ([#4395](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/4395))
  * Fix `SqlConnectionDetails` to parse PostgreSQL data source URIs correctly.
    ([#4444](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/4444))
* Use 1.16.0 of OpenTelemetry.Instrumentation.AspNet ([#591](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/591))
  * Fix route template token matching so short route parameters no longer throw
    `IndexOutOfRangeException` during route extraction.
    ([#4340](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/4340))
  * Fix route template extraction for routes with missing MVC route values or
    `null` defaults.
    ([#4344](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/4344))
* Use 1.16.0 of OpenTelemetry.Instrumentation.AspNetCore ([#591](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/591))
  * Fix enrichment methods being invoked multiple times during span processing.
    ([#4015](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/4015))
* Use 1.16.0 of OpenTelemetry.Instrumentation.AWS ([#591](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/591))
  * Fix suppression scope leakage when `SuppressDownstreamInstrumentation` is
    enabled.
    ([#4304](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/4304))
* Use 1.16.0 of OpenTelemetry.Instrumentation.AWSLambda ([#591](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/591))
  * Update `System.Text.Json` for `netstandard2.0` to `8.0.5`.
    ([#4154](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/4154))
* Use 1.16.0-beta.1 of OpenTelemetry.Instrumentation.EntityFrameworkCore ([#591](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/591))
  * Fix SQL query text sanitization for malformed bracketed identifiers in `FROM`
    clauses to avoid leaking following literal values.
    ([#4317](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/4317))
  * Fix SQL query text sanitization performance for malformed `FROM` clauses with
    repeated unterminated bracketed identifiers.
    ([#4339](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/4339))
  * Fix `db.query.parameter.<key>` attributes to always emit the value as a
    string.
    ([#4395](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/4395))
  * Fix `SqlConnectionDetails` to parse PostgreSQL data source URIs correctly.
    ([#4444](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/4444))
* Use 1.16.0-beta.1 of OpenTelemetry.Instrumentation.Hangfire ([#591](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/591))
  * Fix baggage propagation cleanup so baggage extracted for one job is cleared
    and the previous ambient baggage is restored after the job completes.
    ([#4288](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/4288))
* Use 1.16.0-beta.1 of OpenTelemetry.Instrumentation.Wcf ([#591](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/591))
  * Fix server-side exception recording that could circumvent
    `IncomingRequestFilter` for filtered faulting requests.
    ([#4306](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/4306))
  * Fix `ArgumentNullException` thrown by `TelemetryEndpointBehavior` when an
    endpoint operation has a `null` Action.
    ([#4026](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/4026))
  * Fix non-session WCF client channels being wrapped in instrumented channel
    types that incorrectly advertised session support.
    ([#4368](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/4368))
  * Fix async WCF client operations throwing exceptions when `ExecutionContext`
    flow was suppressed.
    ([#4378](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/4378))

## 1.8.0

### BREAKING CHANGES

* Use 1.16.0 of OpenTelemetry ([#572](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/572))
  * Explicit histogram boundaries no longer allow more than 10 million values.
    ([#7165](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7165))

### New features

* Use 1.16.0 of OpenTelemetry ([#572](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/572))
  * Added an `ObservedTimestamp` property to `LogRecord`.
    ([#6979](https://github.com/open-telemetry/opentelemetry-dotnet/pull/6979))
  * `OpenTelemetrySdkEventSource` now supports the W3C randomness flag.
    ([#7301](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7301))
  * Stop validating View-provided metric stream `Name` against the instrument
    name syntax.
    ([#7300](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7300))
* Use 1.16.0 of OpenTelemetry.Api ([#572](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/572))
  * `TraceContextPropagator` now supports the W3C randomness flag.
    ([#7301](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7301))
* Use 1.16.0 of OpenTelemetry.Exporter.OpenTelemetryProtocol ([#572](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/572))
  * Added opt-in support for gzip compression via the
    `OtlpExporterOptions.Compression` property and the
    `OTEL_EXPORTER_OTLP_COMPRESSION` environment variable.
    ([#7055](https://github.com/open-telemetry/opentelemetry-dotnet/issues/7055))
  * Handle `Retry-After` response headers that specify a date instead of a delay.
    ([#7364](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7364))
* Use 1.15.1-beta.2 of OpenTelemetry.Instrumentation.StackExchangeRedis ([#572](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/572))
  * Add instrumentation scope version and schema URL to traces.
    ([#4095](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/4095))
* Use 1.15.1-beta.2 of OpenTelemetry.Resources.Process ([#572](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/572))
  * Add new process resource attribute `process.creation.time`.
    ([#4036](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/4036))

### Bug Fixes

* Use 1.16.0 of OpenTelemetry ([#572](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/572))
  * Fixed incorrect validation of `OTEL_BSP_*` and `OTEL_BLRP_*` environment
    variables.
    ([#7187](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7187))
  * Fixed observable instrument callbacks running once per reader instead of
    once per collection cycle.
    ([#7188](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7188))
  * Added exception safety for user-supplied `ExemplarReservoir` implementations.
    ([#7277](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7277))
  * Fixed a circular reference which could cause a `LoggerProvider` to fail to
    resolve.
    ([#7308](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7308))
* Use 1.16.0 of OpenTelemetry.Api ([#572](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/572))
  * Fixed `BaggagePropagator` to correctly follow key and value encoding rules
    as per the W3C Baggage specification.
    ([#7051](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7051))
  * Fixed `TraceContextPropagator` to deduplicate duplicate `tracestate` keys
    instead of discarding the entire `tracestate` header.
    ([#7309](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7309))
* Use 1.16.0 of OpenTelemetry.Exporter.OpenTelemetryProtocol ([#572](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/572))
  * Fixed `NullReferenceException` when exporting logs if the scope key is null.
    ([#7186](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7186))
  * Fixed disk retry data being stored incorrectly when using persistent storage
    retry.
    ([#7228](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7228))
  * Reverted `OtlpLogExporter` from using `IHttpClientFactory` on .NET 8+ to
    resolve circular dependency issues with certain DI containers, then re-enabled
    it for named clients without triggering circular dependencies.
    ([#7234](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7234),
    [#7298](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7298))
  * Reduced the overhead of GZip compression.
    ([#7275](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7275))
  * Cached pre-serialized resource bytes to avoid re-encoding on every OTLP
    export.
    ([#7303](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7303))
  * Do not enable the integration with `IHttpClientFactory` when mTLS is enabled.
    ([#7305](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7305))
  * `observed_time_unix_nano` will no longer always be identical to
    `time_unix_nano` when using the logs bridge API.
    ([#6979](https://github.com/open-telemetry/opentelemetry-dotnet/pull/6979))
  * Fixed the retry deadline check so a `Retry-After` delay that would extend a
    retry beyond the configured export timeout now correctly fails fast.
    ([#7375](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7375))
* Use 1.15.1-beta.2 of OpenTelemetry.Instrumentation.StackExchangeRedis ([#572](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/572))
  * Fixed `db.query.text` not respecting `SetVerboseDatabaseStatements` when the
    new database semantic conventions are enabled.
    ([#4245](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/4245))
  * Flush commands on every `FlushInterval` tick regardless of parent `Activity`
    completion when `Enrich` and `Filter` are unset.
    ([#4398](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/4398))
* Use 1.15.1-beta.2 of OpenTelemetry.Instrumentation.Wcf ([#572](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/572))
  * Revert the `System.Security.Cryptography.Xml` dependency version update for
    .NET 8, 9, and 10 to `4.7.1` introduced in 1.15.1-beta.1.
    ([#4266](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/4266))
* Use 1.16.0 of OpenTelemetry.Extensions.Hosting ([#572](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/572))

## 1.7.0

### BREAKING CHANGES

* Use 1.15.3 of OpenTelemetry.Api ([#528](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/528))
  * Fixed `tracestate` parsing to reject keys that do not
    begin with a lowercase letter, including keys beginning with digits, to
    align with the W3C Trace Context specification.
    ([#7065](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7065))
* Use 1.15.3 of OpenTelemetry.Exporter.OpenTelemetryProtocol ([#528](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/528))
  * Fixed an insecure disk retry default. Disk retry now
    requires `OTEL_DOTNET_EXPERIMENTAL_OTLP_DISK_RETRY_DIRECTORY_PATH` when
    `OTEL_DOTNET_EXPERIMENTAL_OTLP_RETRY=disk` is configured.
    ([#7106](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7106))

### New features

* Use 1.15.3 of OpenTelemetry.Exporter.OpenTelemetryProtocol ([#528](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/528))
  * `OtlpLogExporter` now uses `IHttpClientFactory` on .NET 8+, matching the
    behavior of the trace and metrics exporters.
    ([#7109](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7109))
* Use 1.15.1 of OpenTelemetry.Instrumentation.AWS ([#528](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/528))
  * Add the `aws.s3.bucket` and `aws.s3.key` attributes to S3 spans.
    ([#4029](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/4029))
* Use 1.15.1-beta.1 of OpenTelemetry.Instrumentation.EntityFrameworkCore ([#528](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/528))
  * Add instrumentation schema URL to traces when using either the old or new
    database Semantic Conventions, but not when both are used together.
    ([#4078](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/4078))
* Use 1.15.1 of OpenTelemetry.Instrumentation.Http ([#528](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/528))
  * Recognize the HTTP QUERY method for `http.request.method` (except for .NET 9.0).
    ([#3969](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/3969))

### Bug Fixes

* Use 1.15.3 of OpenTelemetry ([#528](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/528))
  * Fix resource leak in batch and periodic exporting task workers for Blazor/WASM.
    ([#7069](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7069))
  * Fixed `LogRecord.LogLevel` to preserve `LogLevel.None` and handle
    unspecified or out-of-range severities without returning invalid enum values.
    ([#7092](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7092))
  * Fixed `OTEL_TRACES_SAMPLER_ARG` handling to treat out-of-range, `NaN`, and
    infinite values as invalid and fall back to the default ratio when using
    `traceidratio` and `parentbased_traceidratio` samplers.
    ([#7103](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7103))
* Use 1.15.3 of OpenTelemetry.Api ([#528](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/528))
  * Fix baggage and trace headers not respecting the maximum length in some cases.
    ([#7061](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7061))
  * Improve efficiency of parsing of baggage and B3 propagation headers.
    ([#7061](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7061))
  * Fixed `BaggagePropagator` to trim optional whitespace (OWS) around `=`
    separators when parsing the `baggage` header, as required by the
    [W3C Baggage specification](https://www.w3.org/TR/baggage/).
    ([#7009](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7009))
  * Fixed `BaggagePropagator` to strip baggage properties (e.g. `;metadata`)
    from values when parsing the `baggage` header.
    ([#7009](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7009))
* Use 1.15.3 of OpenTelemetry.Exporter.OpenTelemetryProtocol ([#528](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/528))
  * Fixed an issue in persistent storage cleanup where malformed `.blob`, `.tmp`,
    or `.lock` filenames could throw and interrupt maintenance.
    ([#7108](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7108))
  * Fixed an issue in OTLP/gRPC retry handling when parsing gRPC statuses.
    ([#7064](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7064))
  * Fixed an issue with OTLP disk retry storage where metrics and logs used the
    traces storage directory. Disk retry storage is now separated by signal using
    `traces`, `metrics`, and `logs` directories.
    ([#7074](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7074))
  * Fixed full OTLP endpoint being logged by internal diagnostics.
    ([#7116](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7116))
  * Fix `OTEL_SPAN_ATTRIBUTE_VALUE_LENGTH_LIMIT` not being applied.
    ([#7115](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7115))
* Use 1.15.3 of OpenTelemetry.Extensions.Hosting ([#528](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/528))
* Use 1.15.2 of OpenTelemetry.Instrumentation.AspNet ([#528](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/528))
* Use 1.15.2 of OpenTelemetry.Instrumentation.AspNetCore ([#528](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/528))
  * The value of the `http.route` attribute is now aligned with ASP.NET Core itself.
    ([#3992](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/3992))
  * Fix `http.route` for the root path for Razor Pages.
    ([#4016](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/4016))
* Use 1.15.1 of OpenTelemetry.Instrumentation.AWS ([#528](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/528))
  * Fix incorrect type for the `aws.dynamodb.table_names` attribute.
    ([#4013](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/4013))
* Use 1.15.1 of OpenTelemetry.Instrumentation.AWSLambda ([#528](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/528))
  * Fix `faas.max_memory` overflow for Lambda memory settings at or above 2048 MB.
    ([#4125](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/4125))
* Use 1.0.0-beta.6 of OpenTelemetry.Instrumentation.Cassandra ([#528](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/528))
* Use 1.15.1-beta.1 of OpenTelemetry.Instrumentation.ElasticsearchClient ([#528](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/528))
* Use 1.15.1-beta.1 of OpenTelemetry.Instrumentation.EntityFrameworkCore ([#528](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/528))
  * Fix `IndexOutOfRangeException` when parsing SQL statements.
    ([#4139](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/4139))
* Use 1.15.1-beta.1 of OpenTelemetry.Instrumentation.GrpcNetClient ([#528](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/528))
* Use 1.15.1-beta.1 of OpenTelemetry.Instrumentation.Hangfire ([#528](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/528))
  * Add a fallback to the default Hangfire display name when `DisplayNameFunc`
    is set to null.
    ([#4129](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/4129))
  * Update Hangfire job parameter key used to store the `enqueued-at` timestamp
    from `"OpenTelemetry.EnqueuedAt"` to `"opentelemetry_enqueued_at"` to fix compatibility
    with MongoDB.
    ([#4025](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/4025))
* Use 1.15.1-beta.1 of OpenTelemetry.Instrumentation.Owin ([#528](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/528))
  * Fixed a startup regression in `AddOwinInstrumentation` for applications
    which do not register `IConfiguration` in DI.
    ([#4146](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/4146))
* Use 1.15.1-beta.1 of OpenTelemetry.Instrumentation.Process ([#528](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/528))
* Use 1.15.1-beta.1 of OpenTelemetry.Instrumentation.Quartz ([#528](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/528))
* Use 1.15.1 of OpenTelemetry.Instrumentation.Runtime ([#528](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/528))
* Use 1.15.2 of OpenTelemetry.Instrumentation.SqlClient ([#528](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/528))
  * Fix `IndexOutOfRangeException` when parsing SQL statements.
    ([#4139](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/4139))
* Use 1.15.1-beta.1 of OpenTelemetry.Instrumentation.StackExchangeRedis ([#528](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/528))
* Use 1.15.1-beta.1 of OpenTelemetry.Instrumentation.Wcf ([#528](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/528))
  * Update `System.Security.Cryptography.Xml` dependency versions for .NET 8, 9
    and 10 to pick up fixes for [GHSA-w3x6-4m5h-cxqf](https://github.com/dotnet/runtime/security/advisories/GHSA-w3x6-4m5h-cxqf)
    and [GHSA-37gx-xxp4-5rgx](https://github.com/dotnet/runtime/security/advisories/GHSA-37gx-xxp4-5rgx).
    ([#4103](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/4103))
  * Fixed an issue where instrumented WCF channel `Begin*` methods threw an
    `ArgumentNullException` when `AsyncCallback` was `null`.
    ([#4164](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/4164))
* Use 1.15.1-beta.1 of OpenTelemetry.Resources.Container ([#528](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/528))
* Use 1.15.1-beta.1 of OpenTelemetry.Resources.Host ([#528](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/528))
* Use 1.15.1-beta.1 of OpenTelemetry.Resources.OperatingSystem ([#528](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/528))
* Use 1.15.1-beta.1 of OpenTelemetry.Resources.Process ([#528](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/528))
* Use 1.15.1-beta.1 of OpenTelemetry.Resources.ProcessRuntime ([#528](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/528))

## 1.6.1

### Bug Fixes

* Use 1.15.2 of OpenTelemetry ([#513](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/513))
  * Added Task-based worker support for `BatchExportProcessor` and
    `PeriodicExportingMetricReader` to enable OpenTelemetry to work in
    single-threaded WebAssembly environments such as Blazor and Uno Platform.
    ([#6379](https://github.com/open-telemetry/opentelemetry-dotnet/pull/6379))
* Use 1.15.2 of OpenTelemetry.Exporter.OpenTelemetryProtocol ([#513](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/513))
  * Limit how much of the response body is read when export fails and
    error logging is enabled.
    ([#7017](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7017))
* Use 1.15.2 of OpenTelemetry.Extensions.Hosting ([#513](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/513))

## 1.6.0

### BREAKING CHANGES

* Use 1.15.1 of OpenTelemetry.Api ([#496](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/496))
  * The Baggage API implements the latest [Baggage API
    specification](https://github.com/open-telemetry/opentelemetry-specification/blob/v1.36.0/specification/baggage/api.md),
    which disallows empty baggage names and treats baggage names and values as case
    sensitive.
    ([#6931](https://github.com/open-telemetry/opentelemetry-dotnet/pull/6931))
* Use 1.15.1 of OpenTelemetry.Instrumentation.AspNetCore ([#477](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/477))
  * For gRPC server spans, span status is now follow the OpenTelemetry Semantic
    Conventions. Only the following gRPC status codes set span status to `Error`:
    `UNKNOWN`, `DEADLINE_EXCEEDED`, `UNIMPLEMENTED`, `INTERNAL`, `UNAVAILABLE`,
    and `DATA_LOSS`. Previously, all non-OK status codes were treated as errors.
    ([#3902](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/3902))

### Bug Fixes

* Use 1.15.1 of OpenTelemetry ([#496](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/496))
  * Fixed `Tracer.StartSpan()` leaving the new span as `Activity.Current` when
    the previous activity was stopped by another thread during span creation.
    ([#6257](https://github.com/open-telemetry/opentelemetry-dotnet/issues/6257))
  * Fixed `OverflowException` in `TraceIdRatioBasedSampler` when trace ID bytes
    produced `long.MinValue`.
    ([#6928](https://github.com/open-telemetry/opentelemetry-dotnet/issues/6928))
  * Fixed precision issues when using `Histogram<float>` with custom
    `HistogramBucketBoundaries`.
    ([#6866](https://github.com/open-telemetry/opentelemetry-dotnet/issues/6866))
  * Fixed a thread-safety issue in `LogRecordSharedPool.Rent()`.
    ([#6833](https://github.com/open-telemetry/opentelemetry-dotnet/pull/6833))
  * Fixed observable instruments (ObservableCounter, ObservableUpDownCounter,
    ObservableGauge) continuing to export stale data points after a callback
    stops reporting a series.
    ([#5950](https://github.com/open-telemetry/opentelemetry-dotnet/issues/5950))
* Use 1.15.1 of OpenTelemetry.Exporter.OpenTelemetryProtocol ([#496](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/496))
* Use 1.15.1 of OpenTelemetry.Extensions.Hosting ([#496](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/496))
  * Fix NullReferenceException when `OTEL_SDK_DISABLED=true`.
    ([#6869](https://github.com/open-telemetry/opentelemetry-dotnet/pull/6869))

## 1.5.3

### Bug Fixes

* Use 1.15.1 of OpenTelemetry.Instrumentation.AspNet ([#473](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/473))
  * Propagate baggage before `Activity` is created.
    ([#3820](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/3820))
* Use 1.15.1 of OpenTelemetry.Instrumentation.SqlClient ([#473](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/473))
  * Fix incorrect `db.query.summary` when table names include a schema and are
    enclosed in brackets (e.g. `[dbo].[Person]`).
    ([#3897](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/3897))

## 1.5.2

### Bug Fixes

* Use 1.15.0 of OpenTelemetry.Instrumentation.SqlClient ([#418](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/418))

## 1.5.1

### Bug Fixes

* Use 1.15.0-beta.2 of OpenTelemetry.Resources.Host ([#417](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/417))
  * Fixed `host.arch` attribute to return `amd64` instead of `x64` for X64 architecture.
    ([#3811](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/3811))

## 1.5.0

### BREAKING CHANGES

* Use 1.15.0-rc.1 of OpenTelemetry.Instrumentation.SqlClient ([#398](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/398))
  * Remove support for the `OTEL_SEMCONV_STABILITY_OPT_IN` configuration option.
    ([#3592](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/3592))

### New features

* Use 1.15.0 of OpenTelemetry ([#398](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/398))
  * Added support for the `OTEL_SDK_DISABLED` environment variable in TracerProvider,
    MeterProvider, and LoggerProvider. When `OTEL_SDK_DISABLED=true`,
    the SDK returns no-op implementations for all telemetry signals.
    The `OTEL_SDK_DISABLED` environment variable is only evaluated upon application
    startup, later changes have no effect.
    ([#6568](https://github.com/open-telemetry/opentelemetry-dotnet/pull/6568))
  * Added support for `Meter.TelemetrySchemaUrl` property.
    ([#6714](https://github.com/open-telemetry/opentelemetry-dotnet/pull/6714))
* Use 1.15.0 of OpenTelemetry.Api ([#398](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/398))
  * Added a new overload for `TracerProvider.GetTracer` which accepts an optional
    `string? schemaUrl` parameter, allowing a schema URL to be set on the `Tracer`.
    ([#6736](https://github.com/open-telemetry/opentelemetry-dotnet/pull/6736))
* Use 1.15.0 of OpenTelemetry.Exporter.OpenTelemetryProtocol ([#398](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/398))
  * Added mTLS configuration support for the OTLP exporter (client cert/key and
    CA certificate options).
    ([#6343](https://github.com/open-telemetry/opentelemetry-dotnet/pull/6343))
  * Added `LowMemory` temporality as an option in the OTLP metrics exporter.
    ([#6648](https://github.com/open-telemetry/opentelemetry-dotnet/pull/6648))
  * Added `UserAgentProductIdentifier` property to `OtlpExporterOptions` to allow
    custom product identifiers to be prepended to the User-Agent header. When set,
    the custom identifier is prepended with a space separator to the default
    User-Agent string (e.g., `MyApp/1.0 OTel-OTLP-Exporter-Dotnet/1.15.0`).
    ([#6686](https://github.com/open-telemetry/opentelemetry-dotnet/pull/6686))
  * Added support for `ActivitySource.TelemetrySchemaUrl` property.
    ([#6730](https://github.com/open-telemetry/opentelemetry-dotnet/pull/6730))
  * Added support for `Meter.TelemetrySchemaUrl` property.
    ([#6731](https://github.com/open-telemetry/opentelemetry-dotnet/pull/6731))
  * Added support for `OTEL_EXPORTER_OTLP_METRICS_DEFAULT_HISTOGRAM_AGGREGATION`
    environment variable to configure the default histogram aggregation for
    histogram instruments. Valid values are `explicit_bucket_histogram` (default)
    and `base2_exponential_bucket_histogram`. Explicit views configured via
    `AddView` take precedence over this setting.
    ([#6778](https://github.com/open-telemetry/opentelemetry-dotnet/pull/6778))
* Use 1.15.0 of OpenTelemetry.Extensions.Hosting ([#398](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/398))
* Use 1.15.0 of OpenTelemetry.Instrumentation.AspNet ([#398](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/398))
  * Metrics and spans report telemetry schema URL v1.36.0.
    ([#3686](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/3686))
* Use 1.15.0 of OpenTelemetry.Instrumentation.AspNetCore ([#398](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/398))
* Use 1.15.0 of OpenTelemetry.Instrumentation.AWS ([#398](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/398))
* Use 1.15.0 of OpenTelemetry.Instrumentation.AWSLambda ([#398](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/398))
* Use 1.0.0-beta.5 of OpenTelemetry.Instrumentation.Cassandra ([#398](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/398))
* Use 1.15.0-beta.1 of OpenTelemetry.Instrumentation.ElasticsearchClient ([#398](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/398))
  * Add `net8.0` and `net10.0` target frameworks.
    ([#3717](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/3717))
* Use 1.15.0-beta.1 of OpenTelemetry.Instrumentation.EntityFrameworkCore ([#398](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/398))
  * Improve SQL parsing for sanitization and summary generation.
    ([#3627](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/3627),
    [#3662](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/3662),
    [#3663](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/3663),
    [#3671](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/3671))
  * Make additional attributes available on Activity start.
    ([#3675](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/3675))
  * Metrics and spans report telemetry schema URL v1.33.0.
    ([#3680](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/3680))
* Use 1.15.0-beta.1 of OpenTelemetry.Instrumentation.GrpcNetClient ([#398](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/398))
* Use 1.15.0-beta.1 of OpenTelemetry.Instrumentation.Hangfire ([#398](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/398))
* Use 1.15.0 of OpenTelemetry.Instrumentation.Http ([#398](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/398))
* Use 1.15.0-beta.1 of OpenTelemetry.Instrumentation.Owin ([#398](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/398))
* Use 1.15.0-beta.1 of OpenTelemetry.Instrumentation.Process ([#398](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/398))
* Use 1.15.0-beta.1 of OpenTelemetry.Instrumentation.Quartz ([#398](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/398))
* Use 1.15.0 of OpenTelemetry.Instrumentation.Runtime ([#398](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/398))
* Use 1.15.0-rc.1 of OpenTelemetry.Instrumentation.SqlClient ([#398](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/398))
  * Improve SQL parsing for sanitization and summary generation.
    ([#3627](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/3627),
    [#3662](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/3662),
    [#3663](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/3663),
    [#3671](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/3671))
  * Make additional attributes available on Activity start.
    ([#3675](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/3675))
  * Metrics and spans report telemetry schema URL v1.33.0.
    ([#3680](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/3680))
* Use 1.15.0-beta.1 of OpenTelemetry.Instrumentation.StackExchangeRedis ([#398](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/398))
* Use 1.15.0-beta.1 of OpenTelemetry.Instrumentation.Wcf ([#398](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/398))
* Use 1.15.0-beta.1 of OpenTelemetry.Resources.Container ([#398](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/398))
* Use 1.15.0-beta.1 of OpenTelemetry.Resources.Host ([#398](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/398))
* Use 1.15.0-beta.1 of OpenTelemetry.Resources.OperatingSystem ([#398](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/398))
* Use 1.15.0-beta.1 of OpenTelemetry.Resources.Process ([#398](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/398))
* Use 1.15.0-beta.1 of OpenTelemetry.Resources.ProcessRuntime ([#398](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/398))

### Bug Fixes

* Use 1.15.0 of OpenTelemetry ([#398](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/398))
  * Improve performance and reduce memory consumption for metrics histograms.
    ([#6715](https://github.com/open-telemetry/opentelemetry-dotnet/pull/6715))
  * Decode `value` in OTEL_RESOURCE_ATTRIBUTES environment variable.
    ([#6737](https://github.com/open-telemetry/opentelemetry-dotnet/pull/6737))
* Use 1.15.0 of OpenTelemetry.Exporter.OpenTelemetryProtocol ([#398](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/398))
  * Fix `NullReferenceException` when no bucket boundaries configured for a view.
    ([#6773](https://github.com/open-telemetry/opentelemetry-dotnet/pull/6773))

## 1.4.1

### New features

* Use 1.14.0 of OpenTelemetry.Instrumentation.AspNet ([#399](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/399))
* Use 1.14.0-beta.2 of OpenTelemetry.Instrumentation.Hangfire ([#399](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/399))
  * Add metrics instrumentation support.
    ([#3258](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/3258))

### Bug Fixes

* Use 1.14.2 of OpenTelemetry.Instrumentation.AWS ([#399](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/399))
  * Update minimal supported version of AWSSDK.Core to 4.0.3.3 to resolve
    [GHSA-9cvc-h2w8-phrp](https://github.com/advisories/GHSA-9cvc-h2w8-phrp).
* Use 1.14.2 of OpenTelemetry.Instrumentation.AWSLambda ([#399](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/399))
  * Fix issue when using ADOT auto-instrumentation which includes a version
    of OpenTelemetry.Instrumentation.AWSLambda in the Lambda layer.
  * Update minimal supported version of AWSSDK.Core to 4.0.3.3 to resolve
    [GHSA-9cvc-h2w8-phrp](https://github.com/advisories/GHSA-9cvc-h2w8-phrp).
* Use 10.0.0 of Microsoft.Extensions.Configuration.EnvironmentVariables when
  targeting .NET 10.
  ([#399](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/399))

## 1.4.0

### BREAKING CHANGES

* Add `net10.0` target.
  ([#219](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/219))
* Use 1.14.0 of OpenTelemetry ([#273](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/273))
  * When targeting net8.0, the package now depends on version 8.0.0 of the
    Microsoft.Extensions.DependencyInjection.Abstractions,
    Microsoft.Extensions.Diagnostics.Abstractions and
    Microsoft.Extensions.Logging.Configuration NuGet packages.
    ([#6667](https://github.com/open-telemetry/opentelemetry-dotnet/pull/6327))
  * Update Microsoft.Extensions.* dependencies to 10.0.0 for .NET Framework and
    .NET Standard.
    ([#6667](https://github.com/open-telemetry/opentelemetry-dotnet/pull/6667))
* Use 1.14.0-rc.1 of OpenTelemetry.Instrumentation.AspNet ([#273](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/273))
  * Renamed `MeterProviderBuilderExtensions` and
    `TracerProviderBuilderExtensions` to
    `AspNetInstrumentationMeterProviderBuilderExtensions`
    and `AspNetInstrumentationTracerProviderBuilderExtensions` respectively.
    ([#2910](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/2910))
  * Made metrics generation independent from traces.
    Tracing must no longer be enabled to calculate metrics. A compatible version
    of `OpenTelemetry.Instrumentation.AspNet.TelemetryHttpModule` is required.
    ([#2970](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/2970))
  * Metrics related option renamed:
    * delegate `AspNetMetricsInstrumentationOptions.EnrichFunc` to
      `AspNetMetricsInstrumentationOptions.EnrichWithHttpContextAction`,
    * property `AspNetMetricsInstrumentationOptions.Enrich` to
      `AspNetMetricsInstrumentationOptions.EnrichWithHttpContext`.
    ([#3070](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/3070))
  * Change in public API contract.
    All usages of `HttpRequest`, `HttpResponse` and `HttpContext` replaced by
    `HttpRequestBase`, `HttpResponseBase` and `HttpContextBase` respectively.
    ([#3110](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/3110))
  * Updated OpenTelemetry core component version(s) to `1.14.0`.
    ([#3403](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/3403))
* Use 1.14.0 of OpenTelemetry.Instrumentation.AspNetCore ([#273](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/273))
  * Updated OpenTelemetry core component version(s) to `1.14.0`.
    ([#3403](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/3403))
* Use 1.14.0 of OpenTelemetry.Instrumentation.AWSLambda ([#273](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/273))
  * Update Amazon.Lambda.Core dependency from 2.2.0 to 2.8.0 which reworks the
    internal logic for determining the trace id created by AWS Lambda.
    ([#3410](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/3410))
* Use 1.14.0-beta.2 of OpenTelemetry.Instrumentation.EntityFrameworkCore ([#273](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/273))
  * The `SetDbStatementForStoredProcedure` and
    `SetDbStatementForText` properties have been removed. Behaviors related to this
    option are now always enabled.
    ([#3072](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/3072))
  * `db.system.name` now only sets names that are explicitly
    defined in the Semantic Conventions for databases.
    ([#3075](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/3075))
  * Updated OpenTelemetry core component version(s) to `1.14.0`.
    ([#3403](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/3403))
* Use 1.14.0-beta.1 of OpenTelemetry.Instrumentation.Hangfire ([#273](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/273))
  * Updated OpenTelemetry core component version(s) to `1.14.0`.
    ([#3403](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/3403))
* Use 1.14.0-beta.1 of OpenTelemetry.Instrumentation.Owin ([#273](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/273))
  * Updated OpenTelemetry core component version(s) to `1.14.0`.
    ([#3403](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/3403))
* Use 1.14.0-beta.1 of OpenTelemetry.Instrumentation.SqlClient ([#273](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/273))
  * The `SetDbStatementForText` property has been removed.
    Behaviors related to this option are now always enabled.
    ([#3072](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/3072))
  * The `Enrich`, `Filter` and `RecordException` properties
    have been removed for .NET Framework where they were non-functional.
    ([#3079](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/3079))
  * The `Enrich` property has been renamed to
    `EnrichWithSqlCommand` and no longer passes an event name to the delegate.
    ([#3080](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/3080))
  * Updated OpenTelemetry core component version(s) to `1.14.0`.
    ([#3403](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/3403))
* Use 1.14.0-beta.1 of OpenTelemetry.Instrumentation.StackExchangeRedis ([#273](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/273))
  * Introduce `RedisInstrumentationContext` and use it as context for `Filter`
    ([#2977](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/2977))
  * Updated OpenTelemetry core component version(s) to `1.14.0`.
    ([#3403](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/3403))
* Use 1.14.0-beta.1 of OpenTelemetry.Instrumentation.Wcf ([#273](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/273))
  * Adjust to breaking changes from `OpenTelemetry.Instrumentation.AspNet` version
    `1.13.0-beta.1`. Fixing span hierarchy when hosted in ASP.NET.
    ([#3151](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/3151))
  * Updated OpenTelemetry core component version(s) to `1.14.0`.
    ([#3403](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/3403))
* Use 1.14.0-beta.1 of OpenTelemetry.Resources.Host ([#273](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/273))
  * Updated OpenTelemetry core component version(s) to `1.14.0`.
    ([#3403](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/3403))

### New features

* Use 1.14.0 of OpenTelemetry ([#273](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/273))
  * Added a verification to ensure that a `MetricReader` can only be registered
    to a single `MeterProvider`, as required by the OpenTelemetry specification.
    ([#6458](https://github.com/open-telemetry/opentelemetry-dotnet/pull/6458))
  * Added `FormatMessage` configuration option to self-diagnostics feature. When
    set to `true` (default is false), log messages will be formatted by replacing
    placeholders with actual parameter values for improved readability.
  * Add support for .NET 10.0.
    ([#6307](https://github.com/open-telemetry/opentelemetry-dotnet/pull/6307))
* Use 1.14.0 of OpenTelemetry.Exporter.OpenTelemetryProtocol ([#273](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/273))
  * If `EventName` is specified either through `ILogger` or the experimental
    log bridge API, it is exported as `EventName` by default instead of
    `logrecord.event.name` which was previously behind the
    `OTEL_DOTNET_EXPERIMENTAL_OTLP_EMIT_EVENT_LOG_ATTRIBUTES` feature flag.
    Note that exporting `logrecord.event.id` is still behind that same feature
    flag. ([#6306](https://github.com/open-telemetry/opentelemetry-dotnet/pull/6306))
  * Add support for .NET 10.0.
    ([#6307](https://github.com/open-telemetry/opentelemetry-dotnet/pull/6307))
* Use 1.14.0-rc.1 of OpenTelemetry.Instrumentation.AspNet ([#273](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/273))
  * Following attributes are available while sampling:
    * `http.request.method`,
    * `server.address`,
    * `server.port`,
    * `url.path`,
    * `url.query`,
    * `url.scheme`,
    * `user_agent.original`.
    ([#3151](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/3151))
  * Replace static routing tokens with actual values in the route template.
    ([#3160](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/3160))
* Use 1.14.0 of OpenTelemetry.Instrumentation.AspNetCore ([#273](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/273))
  * Added support for listening to ASP.NET Core Blazor activities.
    Configurable with the
    `AspNetCoreTraceInstrumentationOptions.EnableRazorComponentsSupport`
    option which defaults to `true`. Only applies to .NET 10.0 or greater.
    ([#3012](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/3012))
  * Following metrics will now be enabled by default when targeting `.NET10.0` or
    newer framework:
    * **Meter** : `Microsoft.AspNetCore.MemoryPool`
      * `aspnetcore.memory_pool.pooled`
      * `aspnetcore.memory_pool.evicted`
      * `aspnetcore.memory_pool.allocated`
      * `aspnetcore.memory_pool.rented`
    * **Meter** : `Microsoft.AspNetCore.Authentication`
      * `aspnetcore.authentication.authenticate.duration`
      * `aspnetcore.authentication.challenges`
      * `aspnetcore.authentication.forbids`
      * `aspnetcore.authentication.sign_ins`
      * `aspnetcore.authentication.sign_outs`
    * **Meter** : `Microsoft.AspNetCore.Authorization`
      * `aspnetcore.authorization.attempts`
    * **Meter** : `Microsoft.AspNetCore.Identity`
      * `aspnetcore.identity.user.create.duration`
      * `aspnetcore.identity.user.update.duration`
      * `aspnetcore.identity.user.delete.duration`
      * `aspnetcore.identity.user.check_password_attempts`
      * `aspnetcore.identity.user.generated_tokens`
      * `aspnetcore.identity.user.verify_token_attempts`
      * `aspnetcore.identity.sign_in.authenticate.duration`
      * `aspnetcore.identity.sign_in.check_password_attempts`
      * `aspnetcore.identity.sign_in.sign_ins`
      * `aspnetcore.identity.sign_in.sign_outs`
      * `aspnetcore.identity.sign_in.two_factor_clients_remembered`
      * `aspnetcore.identity.sign_in.two_factor_clients_forgotten`
    * **Meter** : `Microsoft.AspNetCore.Components`
      * `aspnetcore.components.navigate`
      * `aspnetcore.components.handle_event.duration`
    * **Meter** : `Microsoft.AspNetCore.Components.Lifecycle`
      * `aspnetcore.components.update_parameters.duration`
      * `aspnetcore.components.render_diff.duration`
      * `aspnetcore.components.render_diff.size`
    * **Meter** : `Microsoft.AspNetCore.Components.Server.Circuits`
      * `aspnetcore.components.circuit.active`
      * `aspnetcore.components.circuit.connected`
      * `aspnetcore.components.circuit.duration`
    ([#3012](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/3012))
  * Add support for .NET 10.0.
    ([#2822](https://github.com/open-telemetry/opentelemetry-dotnet/pull/2822))
* Use 1.14.0 of OpenTelemetry.Instrumentation.AWS ([#273](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/273))
  * Add support for .NET 10.0.
    ([#2822](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/2822))
* Use 1.14.0 of OpenTelemetry.Instrumentation.AWSLambda ([#273](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/273))
  * Add support for .NET 10.0.
    ([#2822](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/2822))
* Use 1.0.0-beta.4 of OpenTelemetry.Instrumentation.Cassandra ([#273](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/273))
  * Add support for .NET 10.0.
    ([#2822](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/2822))
* Use 1.14.0-beta.1 of OpenTelemetry.Instrumentation.ElasticsearchClient ([#273](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/273))
  * Add support for .NET 10.0.
    ([#2822](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/2822))
* Use 1.14.0-beta.2 of OpenTelemetry.Instrumentation.EntityFrameworkCore ([#273](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/273))
  * Added support for detecting Snowflake for the `db.system`/`db.system.name` attributes
    when using `EFCore.Snowflake`.
    ([#2980](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/2980))
  * Add the `server.port` resource attribute when following the new database semantic
    conventions when opted into using the `OTEL_SEMCONV_STABILITY_OPT_IN` environment
    variable.
    ([#3011](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/3011))
  * Extend `db.system.name` values to identity additional providers related to Couchbase,
    DB2, MongoDB, MySQL, Oracle, PostgreSQL and SQLite.
    ([#3025](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/3025))
  * Add `db.query.parameter.<key>` attribute(s) to query spans if opted into using
    the `OTEL_DOTNET_EXPERIMENTAL_EFCORE_ENABLE_TRACE_DB_QUERY_PARAMETERS`
    environment variable.
    ([#3015](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/3015),
    [#3081](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/3081))
  * Add the `db.query.summary` attribute and use it for the trace span name when
    opted into using the `OTEL_SEMCONV_STABILITY_OPT_IN` environment variable.
    ([#3022](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/3022))
  * The `db.statement` and `db.query.text` attributes are now sanitized when using
    specific SQL-like EFCore providers.
    ([#3022](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/3022))
  * Add `net8.0` and `net10.0` targets.
    ([#3519](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/3519))
* Use 1.14.0-beta.1 of OpenTelemetry.Instrumentation.GrpcNetClient ([#273](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/273))
  * Add support for .NET 10.0.
    ([#2822](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/2822))
* Use 1.14.0 of OpenTelemetry.Extensions.Hosting ([#273](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/273))
  * Add support for .NET 10.0.
    ([#2822](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/2822))
* Use 1.14.0 of OpenTelemetry.Instrumentation.Http ([#273](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/273))
  * Add support for .NET 10.0.
    ([#2822](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/2822))
* Use 1.14.0-beta.1 of OpenTelemetry.Resources.OperatingSystem ([#273](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/273))
  * Add support for .NET 10.0.
    ([#2822](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/2822))
* Use 1.14.0-beta.2 of OpenTelemetry.Instrumentation.Process ([#273](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/273))
  * Add support for .NET 10.0.
    ([#2822](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/2822))
  * Add `net8.0` and `net10.0` targets.
    ([#3519](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/3519))
* Use 1.14.0-beta.1 of OpenTelemetry.Resources.Process ([#273](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/273))
  * Add `net8.0` and `net10.0` targets.
    ([#3519](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/3519))
* Use 1.14.0-beta.1 of OpenTelemetry.Resources.ProcessRuntime ([#273](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/273))
  * Add `net8.0` and `net10.0` targets.
    ([#3519](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/3519))
* Use 1.14.0-beta.2 of OpenTelemetry.Instrumentation.Quartz ([#273](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/273))
  * Add support for .NET 10.0.
    ([#2822](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/2822))
* Use 1.14.0 of OpenTelemetry.Instrumentation.Runtime ([#273](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/273))
  * Add support for .NET 10.0.
    ([#2822](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/2822))
* Use 1.14.0-beta.1 of OpenTelemetry.Instrumentation.SqlClient ([#273](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/273))
  * Add `db.query.parameter.<key>` attribute(s) to query spans if opted into using
    the `OTEL_DOTNET_EXPERIMENTAL_SQLCLIENT_ENABLE_TRACE_DB_QUERY_PARAMETERS`
    environment variable. Not supported on .NET Framework.
    ([#3015](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/3015),
    [#3081](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/3081))
  * Add support for .NET 10.0.
    ([#2822](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/2822))
* Use 1.14.0-beta.1 of OpenTelemetry.Instrumentation.StackExchangeRedis ([#273](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/273))
  * Removed the `db.redis.flags` attribute from the implementation
    as it is not part of the Semantic Conventions for Database Client Calls.
    ([#2982](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/2982))
  * The new database semantic conventions can be opted in to by setting
    the `OTEL_SEMCONV_STABILITY_OPT_IN` environment variable. This allows for a
    transition period for users to experiment with the new semantic conventions
    and adapt as necessary. The environment variable supports the following
    values:
    * `database` - emit the new, frozen (proposed for stable) database
      attributes, and stop emitting the old experimental database
      attributes that the instrumentation emitted previously.
    * `database/dup` - emit both the old and the frozen (proposed for stable) database
      attributes, allowing for a more seamless transition.
    * The default behavior (in the absence of one of these values) is to continue
      emitting the same database semantic conventions that were emitted in
      the previous version.
    * Note: this option will be removed after the new database
      semantic conventions are marked stable. At which time this
      instrumentation can receive a stable release, and the old database
      semantic conventions will no longer be supported. Refer to the
      specification for more information regarding the new database
      semantic conventions for
      [spans](https://github.com/open-telemetry/semantic-conventions/blob/v1.28.0/docs/database/database-spans.md).
    ([#3084](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/3084))
  * Add support for .NET 10.0.
    ([#2822](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/2822))
* Use 1.14.0-beta.1 of OpenTelemetry.Resources.Container ([#273](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/273))
  * Add support for .NET 10.0.
    ([#2822](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/2822))
* Use 1.14.0-beta.1 of OpenTelemetry.Resources.Host ([#273](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/273))
  * Added support for the `host.arch` resource attribute in HostDetector for .NET
    only.
    ([#3147](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/3147))
  * Add support for .NET 10.0.
    ([#2822](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/2822))
* Use 1.14.0-beta.1 of OpenTelemetry.Instrumentation.Wcf ([#273](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/273))
  * Added server instrumentation support for `RecordException` option.
    ([#2880](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/2880))
  * Add support for .NET 10.0.
    ([#2822](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/2822))
* Add native AoT annotations.
  ([#358](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/358))

### Bug Fixes

* Use 1.14.0 of OpenTelemetry ([#273](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/273))
  * Fixed parsing of `OTEL_TRACES_SAMPLER_ARG` decimal values to always use `.`
    as the delimiter when using the `traceidratio` sampler, preventing
    locale-specific parsing issues.
    ([#6444](https://github.com/open-telemetry/opentelemetry-dotnet/pull/6444))
  * Fixed an issue where the Base2 Exponential Bucket Histogram did not reset its
    scale to 20 after each collection cycle when using delta aggregation temporality.
    ([#6557](https://github.com/open-telemetry/opentelemetry-dotnet/pull/6557))
* Use 1.14.0 of OpenTelemetry.Exporter.OpenTelemetryProtocol ([#273](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/273))
  * Fixed an issue in .NET Framework where OTLP export of traces, logs, and
    metrics using `OtlpExportProtocol.Grpc` did not correctly set the initial
    write position, resulting in gRPC protocol errors.
    ([#6280](https://github.com/open-telemetry/opentelemetry-dotnet/pull/6280))
  * gRPC calls to export traces, logs, and metrics using `OtlpExportProtocol.Grpc`
    now set the `TE=trailers` HTTP request header to improve interoperability.
    ([#6449](https://github.com/open-telemetry/opentelemetry-dotnet/pull/6449))
  * Improved performance exporting `byte[]` attributes as native binary format
    instead of arrays.
    ([#6534](https://github.com/open-telemetry/opentelemetry-dotnet/pull/6534))
  * Changed histogram protobuf serialization to use packed format for
    `bucket_counts` and `explicit_bounds` to be specification-compliant and fix
    issues with strict OTLP parsers. Lenient parsers should handle both formats.
    ([#6567](https://github.com/open-telemetry/opentelemetry-dotnet/pull/6567))
* Use 1.0.0-beta.4 of OpenTelemetry.Instrumentation.Cassandra ([#273](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/273))
  * Updated `CassandraCSharpDriver` to `3.17.0`.
    ([#2836](https://github.com/open-telemetry/opentelemetry-dotnet/pull/2836))
* Use 1.14.0-beta.2 of OpenTelemetry.Instrumentation.EntityFrameworkCore ([#273](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/273))
  * Fix diacritic identifier parsing hang and improve FROM clause parsing.
    ([#3368](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/3368))
* Use 1.14.0-beta.1 of OpenTelemetry.Instrumentation.Hangfire ([#273](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/273))
  * Fix `FailedToInjectActivityContext` when no `ActivityContext` exists.
    ([#2990](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/2990))
* Use 1.14.0 of OpenTelemetry.Instrumentation.Http ([#273](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/273))
  * Do not change activity status set by EnrichWithHttpWebResponse on .NET Framework.
    ([#2988](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/2988))
* Use 1.14.0-beta.1 of OpenTelemetry.Instrumentation.SqlClient ([#273](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/273))
  * Fix activities not being stopped on .NET Framework when using a global activity
    listener.
    ([#3041](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/3041))
  * Fix diacritic identifier parsing hang and improve FROM clause parsing.
    ([#3368](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/3368))
* Use 1.14.0-beta.1 of OpenTelemetry.Instrumentation.Wcf ([#273](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/273))
  * Fix possible infinite recursion when WCF is hosted in ASP.NET.
    ([#3248](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/3248))
* Address some AoT warnings
  ([#356](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/356))

## 1.3.0

### BREAKING CHANGES

* Remove dependency on `OpenTelemetry.Instrumentation.MySqlData`.
  Add the [MySql.Data.OpenTelemetry](https://www.nuget.org/packages/MySql.Data.OpenTelemetry)
  package to your project if you require MySQL instrumentation. **NOTE**: This
  NuGet package is licensed under the GPL license which may not be suitable for
  all projects.
* Use 1.12.0 of OpenTelemetry.Exporter.OpenTelemetryProtocol ([#145](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/145))
  * Now defaults to exporting over OTLP/HTTP instead of OTLP/gRPC. This change
    could result in a failure to export telemetry unless appropriate measures
    are taken. Additionally, if you explicitly configure the exporter to use OTLP/gRPC
    it may result in a `NotSupportedException` without further configuration.
    Please review issue ([#6209](https://github.com/open-telemetry/opentelemetry-dotnet/pull/6209))
    for additional information and workarounds. ([#6229](https://github.com/open-telemetry/opentelemetry-dotnet/pull/6229))
  * Removed the peer service resolver, which was based on earlier experimental
    semantic conventions that are not part of the stable specification. ([#6005](https://github.com/open-telemetry/opentelemetry-dotnet/pull/6005))
* Use 1.12.0 of OpenTelemetry.Instrumentation.AWS ([#145](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/145))
  * Change default Semantic Convention to 1.28.
  * Update AWSSDK dependencies to v4. ([#2720](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/2720))
* Use 1.12.0-beta.1 of OpenTelemetry.Instrumentation.ElasticsearchClient ([#208](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/208))
  * Replace `db.url` attribute with `url.full` to comply with semantic conventions.
    Redact `username` and `password` part of `url.full`.
    ([#1684](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/1684))
* Use 1.12.0-beta.2 of OpenTelemetry.Instrumentation.SqlClient ([#145](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/145))
  * The `peer.service` and `server.socket.address` attributes are no longer emitted.
    Users should rely on the `server.address` attribute for the same information.
    Note that server.address is only included when the `EnableConnectionLevelAttributes`
    option is enabled. ([#2229](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/2229))
  * When `EnableConnectionLevelAttributes` is enabled, the `server.port` attribute
    will now be written as an integer to be compliant with the semantic conventions.
    Previously, it was written as a string. ([#2233](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/2233))
  * The `EnableConnectionLevelAttributes` option is now enabled by default. ([#2249](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/2249))
  * The `SetDbStatementForStoredProcedure` option has been removed. ([#2284](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/2284))
  * The `EnableConnectionLevelAttributes` option has been removed. ([#2414](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/2414))
  * Enabling `SetDbStatementForText` will no longer capture the raw query text.
    The query is now sanitized. Literal values in the query text are replaced by
    a `?` character. ([#2446](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/2446))

### New features

* Include XML documentation in the `Grafana.OpenTelemetry` and
  `Grafana.OpenTelemetry.Base` NuGet packages.
  [#295](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/295)
* Enable metrics for SQL Client instrumentation
  ([#145](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/145))
* Use 1.12.0 of OpenTelemetry ([#145](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/145))
  * Promoted the MetricPoint reclaim feature for Delta aggregation temporality
    from experimental to stable. ([#5956](https://github.com/open-telemetry/opentelemetry-dotnet/pull/5956))
  * `Meter.Tags` will now be considered when resolving the SDK metric to update
    when measurements are recorded. Meters with the same name and different tags
    will now lead to unique metrics. ([#5982](https://github.com/open-telemetry/opentelemetry-dotnet/pull/5982))
* Use 1.12.0 of OpenTelemetry.Exporter.OpenTelemetryProtocol ([#145](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/145))
  * Added support for exporting instrumentation scope attributes from `ActivitySource.Tags`.
    ([#5897](https://github.com/open-telemetry/opentelemetry-dotnet/pull/5897))
  * Removed dependency on `Google.Protobuf`, `Grpc` and `Grpc.Net.Client` packages.
    ([#6005](https://github.com/open-telemetry/opentelemetry-dotnet/pull/6005))
  * Switched from using the `Google.Protobuf` library for serialization to a custom
    manual implementation of protobuf serialization. ([#6005](https://github.com/open-telemetry/opentelemetry-dotnet/pull/6005))
* Use 1.12.0 of OpenTelemetry.Extensions.Hosting ([#145](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/145))
* Use 1.12.0-beta.1 of OpenTelemetry.Instrumentation.AspNet ([#145](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/145))
  * Updated registration extension code to retrieve environment variables through
    `IConfiguration`. ([#1976](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/1976))
  * The `http.server.request.duration` histogram (measured in seconds) produced
    by the metrics instrumentation in this package now uses the Advice API to set
    default explicit buckets following the OpenTelemetry Specification. ([#2430](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/2430))
* Use 1.12.0 of OpenTelemetry.Instrumentation.AspNetCore ([#145](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/145))
  * The `http.server.request.duration` histogram (measured in seconds) produced
    by the metrics instrumentation in this package now uses the Advice API to set
    default explicit buckets following the OpenTelemetry Specification. ([#2430](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/2430))
  * Added support for listening to ASP.NET Core SignalR activities. Configurable
    with the AspNetCoreTraceInstrumentationOptions.EnableAspNetCoreSignalRSupport
    option which defaults to true. Only applies to .NET 9.0 or greater. ([#2539](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/2539))
* Use 1.12.0 of OpenTelemetry.Instrumentation.AWS ([#145](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/145))
  * Introduce `AWSClientInstrumentationOptions.SemanticConventionVersion` which
    provides a mechanism for developers to opt-in to newer versions of the of the
    OpenTelemetry Semantic Conventions. ([#2367](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/2367))
  * Context propagation data is always added to SQS and SNS requests regardless
    of sampling decision. This enables downstream services to make consistent
    sampling decisions and prevents incomplete traces.
    ([#2447](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/2447))
* Use 1.12.0 of OpenTelemetry.Instrumentation.AWSLambda ([#145](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/145))
  * Introduce `AWSClientInstrumentationOptions.SemanticConventionVersion` which
    provides a mechanism for developers to opt-in to newer versions of the of
    the Open Telemetry Semantic Conventions. ([#2367](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/2367))
* Use 1.0.0-beta.2 of OpenTelemetry.Instrumentation.Cassandra ([#145](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/145))
  * `ActivitySource.Version` is set to NuGet package version. ([#1624](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/1624))
  * Added direct reference to `Newtonsoft.Json` with minimum version of `13.0.1`
    in response to [CVE-2024-21907](https://github.com/advisories/GHSA-5crp-9r3c-p9vr).
    ([#2058](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/2058))
* Use 1.12.0-beta.2 of OpenTelemetry.Instrumentation.EntityFrameworkCore ([#145](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/145))
  * The new database semantic conventions can be opted in to by setting the
    `OTEL_SEMCONV_STABILITY_OPT_IN` environment variable. This allows for a
    transition period for users to experiment with the new semantic conventions
    and adapt as necessary. ([#2130](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/2130))
  * Attribute `db.system` reports `oracle` when `Devart.Data.Oracle.Entity.EFCore`
    is used as a provider. ([#2465](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/2465))
  * Support use with SqlClient instrumentation.
    ([#2280](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/2280),
    [#2829](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/2829))
* Use 1.12.0-beta.1 of OpenTelemetry.Instrumentation.ElasticsearchClient ([#208](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/208))
  * Span status is set based on semantic convention for client spans.
    ([#1538](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/1538))
  * ActivitySource.Version is set to NuGet package version.
    ([#1624](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/1624))
* Use 1.12.0-beta.1 of OpenTelemetry.Instrumentation.GrpcNetClient ([#145](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/145))
* Use 1.12.0-beta.1 of OpenTelemetry.Instrumentation.Hangfire ([#145](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/145))
  * `ActivitySource.Version` is set to NuGet package version. ([#1624](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/1624))
  * Added direct reference to `Newtonsoft.Json` with minimum version of `13.0.1`
    for [CVE-2024-21907](https://github.com/advisories/GHSA-5crp-9r3c-p9vr).
    ([#2058](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/2058))
* Use 1.12.0 of OpenTelemetry.Instrumentation.Http ([#145](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/145))
  * The `http.client.request.duration` histogram (measured in seconds) produced
    by the metrics instrumentation in this package now uses the Advice API to set
    default explicit buckets following the OpenTelemetry Specification. ([#2430](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/2430))
* Use 1.12.0-beta.1 of OpenTelemetry.Instrumentation.Owin ([#145](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/145))
  * Updated activity tags to use new semantic conventions attribute schema. ([#2028](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/2028))
  * Updated registration extension code to retrieve environment variables through
    `IConfiguration`. ([#1973](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/1973))
  * Updated to depend on the `OpenTelemetry.Api.ProviderBuilderExtensions` (API)
    package instead of the OpenTelemetry (SDK) package. ([#1977](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/1977))
  * The `http.server.request.duration` histogram (measured in seconds) produced
    by the metrics instrumentation in this package now uses the Advice API to set
    default explicit buckets following the OpenTelemetry Specification. ([#2430](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/2430))
* Use 1.12.0-beta.1 of OpenTelemetry.Instrumentation.Process ([#145](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/145))
* Use 1.12.0-beta.1 of OpenTelemetry.Instrumentation.Quartz ([#145](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/145))
* Use 1.12.0 of OpenTelemetry.Instrumentation.Runtime ([#145](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/145))
  * Built-in .NET `System.Runtime` metrics are reported for .NET 9 and greater.
    For details about each individual metric check [.NET Runtime metrics docs page](https://learn.microsoft.com/dotnet/core/diagnostics/built-in-metrics-runtime).
    ([#2339](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/2339))
* Use 1.12.0-beta.2 of OpenTelemetry.Instrumentation.SqlClient ([#145](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/145))
  * The new database semantic conventions can be opted in to by setting the
    `OTEL_SEMCONV_STABILITY_OPT_IN` environment variable. This allows for a
    transition period for users to experiment with the new semantic conventions
    and adapt as necessary. ([#2229](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/2229),
    [#2277](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/2277),
    [#2262](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/2262),
    [#2279](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/2279))
  * The following attributes are now provided when starting an activity for a
    database call: `db.system`, `db.name` (old conventions), `db.namespace` (new
    conventions), `server.address`, and `server.port`. These attributes are now
    available for sampling decisions. ([#2277](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/2277))
  * Add support for `metric db.client.operation.duration` from new database
    semantic conventions on .NET 8+. ([#2309](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/2309))
  * Add support for metric `db.client.operation.duration` from new database
    semantic conventions on .NET Framework. ([#2311](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/2311))
  * The `db.client.operation.duration` histogram (measured in seconds) produced
    by the metrics instrumentation in this package now uses the Advice API to
    set default explicit buckets following the OpenTelemetry Specification. ([#2430](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/2430))
  * Add the `db.operation.name` attribute when `CommandType` is `StoredProcedure`
    to conform to the new semantic conventions. This affects you if you have
    opted into the new conventions. ([#2800](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/2800))
  * Add the `db.query.summary` attribute. This affects you if you have opted into
    the new conventions. ([#2811](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/2811))
  * Added `OTEL_DOTNET_EXPERIMENTAL_SQLCLIENT_ENABLE_TRACE_CONTEXT_PROPAGATION`
    environment variable to propagate trace context to SQL Server databases.
    This will remain experimental while the specification remains in development.
    It is now only available on .NET 8 and newer. ([#2709](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/2709))
* Use 1.12.0-beta.2 of OpenTelemetry.Instrumentation.StackExchangeRedis ([#145](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/145))
  * `System.Reflection.Emit.Lightweight` is referenced only by `netstandard2.0`.
    ([#2667](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/2667))
  * Add support for early filtering of telemetry collection via a `Filter` option
    ([#2804](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/2804))
  * Rename span network attributes to comply with v1.23.0 of Semantic Conventions
    for Database Client Calls ([#2468](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/2468))
* Use 1.12.0-beta.1 of OpenTelemetry.Instrumentation.Wcf ([#145](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/145))
  * Added a `RecordException` property to specify if exceptions should be recorded
    (defaults to `false`). This is only supported by client instrumentation. ([#2271](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/2271))
  * Preserves `IsReadOnly` state of instrumented HTTP Headers. ([#2716](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/2716))
* Use 1.12.0-beta.1 of OpenTelemetry.Resources.Container ([#145](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/145))
* Use 1.12.0-beta.1 of OpenTelemetry.Resources.Host ([#145](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/145))
* Use 1.12.0-beta.1 of OpenTelemetry.Resources.OperatingSystem ([#145](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/145))
* Use 1.12.0-beta.1 of OpenTelemetry.Resources.Process ([#145](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/145))
* Use 1.12.0-beta.1 of OpenTelemetry.Resources.ProcessRuntime ([#145](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/145))
* Use 3.22.0 of CassandraCSharpDriver
  ([#202](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/202))
* Enable tracing for Cassandra instrumentation (requires the
  `CassandraCSharpDriver.OpenTelemetry` NuGet package to be installed in your application)
  ([#202](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/202))

### Bug Fixes

* Remove reference on System.Text.Json for `net8.0` target framework
  ([#136](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/136))
([#146](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/146))
* Use 1.12.0 of OpenTelemetry ([#145](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/145))
  * Fixed a bug in tracing where `TraceState` set by a custom `Sampler` is not
    applied when creating propagation-only spans. ([#6058](https://github.com/open-telemetry/opentelemetry-dotnet/pull/6058))
* Use 1.12.0 of OpenTelemetry.Exporter.OpenTelemetryProtocol ([#145](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/145))
  * Non-primitive attribute (logs) and tag (traces) values converted using
  * `Convert.ToString` will now format using `CultureInfo.InvariantCulture`. ([#5700](https://github.com/open-telemetry/opentelemetry-dotnet/pull/5700))
  * Fixed an issue causing `NotSupportedException`s to be thrown on startup when
    `AddOtlpExporter` registration extensions are called while using custom dependency
    injection containers which automatically create services (Unity, Grace, etc.).
    ([#5808](https://github.com/open-telemetry/opentelemetry-dotnet/pull/5808))
  * Fixed `PlatformNotSupportedExceptions` being thrown during export when running
  * on mobile platforms which caused telemetry to be dropped silently.
    ([#5821](https://github.com/open-telemetry/opentelemetry-dotnet/pull/5821))
  * Fixed incorrect log serialization of attributes with null values, causing
    some backends to reject logs. ([#6149](https://github.com/open-telemetry/opentelemetry-dotnet/pull/6149))
  * Fixed an issue causing trace exports to fail when Activity.StatusDescription
    exceeds 127 bytes. ([#6119](https://github.com/open-telemetry/opentelemetry-dotnet/pull/6119))
  * Fixed a bug in .NET Framework gRPC export client where the default success export
    response was incorrectly marked as false, now changed to true, ensuring exports
    are correctly marked as successful. ([#6099](https://github.com/open-telemetry/opentelemetry-dotnet/pull/6099))`
* Use 1.12.0-beta.1 of OpenTelemetry.Instrumentation.AspNet ([#145](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/145))
  * Fixed an issue in ASP.NET instrumentation where route extraction failed for
    attribute-based routing with multiple HTTP methods sharing the same route template.
    ([#2250](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/2250))
  * The `http.server.request.duration` histogram (measured in seconds) produced
    by the metrics instrumentation in this package now uses the Advice API to set
    default explicit buckets following the OpenTelemetry Specification. ([#2430](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/2430))
* Use 1.12.0 of OpenTelemetry.Instrumentation.AWS ([#145](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/145))
  * Trace instrumentation will now call the `Activity.SetStatus` API instead of
    the deprecated OpenTelemetry API package extension when setting span status.
    ([#2358](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/2358))
* Use 1.12.0 of OpenTelemetry.Instrumentation.AWSLambda ([#145](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/145))
  * Trace instrumentation will now call the `Activity.SetStatus` API instead of
    the deprecated OpenTelemetry API package extension when setting span status.
    ([#2358](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/2358))
  * Trace instrumentation will not fail with an exception if empty `LambdaContext`
    instance is passed. ([#2457](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/2457))
* Use 1.12.0-beta.2 of OpenTelemetry.Instrumentation.EntityFrameworkCore ([#145](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/145))
  * Trace instrumentation will now call the `Activity.SetStatus` API instead of
    the deprecated OpenTelemetry API package extension when setting span status.
    ([#2358](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/2358))
  * Fixed attribute `db.system` for `Devart.Data.SQLite.Entity.EFCore`,
    `Devart.Data.MySql.Entity.EFCore` and `Devart.Data.PostgreSql.Entity.EFCore`.
    ([#2571](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/2571))
* Use 1.12.0 of OpenTelemetry.Instrumentation.Http ([#145](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/145))
  * Trace instrumentation no longer sets attributes when running on .NET 9 and
    greater because HttpClient now includes native instrumentation which adds
    attributes directly. ([#2314](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/2314))
* Use 1.12.0-beta.1 of OpenTelemetry.Instrumentation.Owin ([#145](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/145))
  * Trace instrumentation will now call the `Activity.SetStatus` API instead of
    the deprecated OpenTelemetry API package extension when setting span status.
    ([#2358](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/2358))
  * Fixed `url.query` value that was incorrectly always set to
    `Microsoft.Owin.ReadableStringCollection`. ([#2732](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/2732))
* Use 1.12.0-beta.1 of OpenTelemetry.Instrumentation.Quartz ([#145](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/145))
  * Trace instrumentation will now call the `Activity.SetStatus` API instead of
    the deprecated OpenTelemetry API package extension when setting span status.
    ([#2358](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/2358))
* Use 1.12.0-beta.2 of OpenTelemetry.Instrumentation.SqlClient ([#145](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/145))
  * Fix issue where IPv6 addresses were improperly parsed from the the connection's
    `DataSource` when used to populate the `server.address` attribute. ([#2674](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/2674))
  * Fixes an issue that throws `IndexOutOfRangeException` in `SqlProcessor` when
    the SQL statement ends with the beginning of a keyword such as `UPDATE`. ([#2674](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/2674))
* Use 1.12.0-beta.1 of OpenTelemetry.Instrumentation.Wcf ([#145](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/145))
  * Trace instrumentation will now call the `Activity.SetStatus` API instead of
    the deprecated OpenTelemetry API package extension when setting span status.
    ([#2358](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/2358))
* Use 1.0.0-rc.18 of OpenTelemetry.Instrumentation.Wcf
  ([#146](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/146))

## 1.2.0

### BREAKING CHANGES

* Drop dependency on MySQL.Data.OpenTelemetry
  ([#131](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/131))
* Drop support for .NET 6. EOL was November 12 2024
  ([#131](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/131))

### New features

* Use 8.0.1 of Microsoft.Extensions.Logging
  ([#128](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/128))
* Use 1.10.0-beta.1 of OpenTelemetry.Instrumentation.AWS
  ([#127](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/127))
* Use 1.10.0-beta.1 of OpenTelemetry.Instrumentation.AWSLambda
  ([#127](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/127))
* Use 0.5.0-beta.7 of OpenTelemetry.Instrumentation.Process
  ([#128](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/128))
* Use 0.1.0-beta.3 of OpenTelemetry.Resources.Process
  ([#128](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/128))

## 1.1.0

### Bug Fixes

* Upgrade reference to System.Text.Json to version 8.0.5, resolving
  [CVE-2024-43485](https://github.com/advisories/GHSA-8g4q-xg66-9fp4)
  ([#123](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/123))

## 1.0.1

This is the first GA release of this distribution.

### BREAKING CHANGES

* Removes AWS and Azure resource detectors.
  ([#114](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/114))
* Drops supports for .NET 7. EOL was May 24 2024
  ([#116](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/116))
* Separates resource detectors and instrumentations. Removes resource detector
  names from `Grafana.OpenTelemetry.Instrumentation` enumeration. Adds new
  `Grafana.OpenTelemetry.ResourceDetectors` enumeration.
  ([#111](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/111))
  ([#119](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/119))

### Bug Fixes

* Remove workaround for stable `service.instance.id` across signals
  ([#108](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/108))
* Use 0.1.0-beta.3 of OpenTelemetry.Resources.Host
  * Fix the bug where macOS was detected as Linux
  ([#1985](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/1985))

### New features

* Adds Operating System resource detector.
  ([#113](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/113))
  ([#121](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/121))
* Add new environment variable `GRAFANA_DOTNET_DISABLE_RESOURCE_DETECTORS`.
  Setting this will cause the provided resource detectors to be disabled.
  ([#111](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/111))
  ([#118](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/118))
  ([#119](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/119))
* Add new environment variable `GRAFANA_DOTNET_RESOURCE_DETECTORS`. Setting this
  will cause only the provided resource detectors to be enabled.
  ([#111](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/111))
  ([#118](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/118))
  ([#119](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/119))

## 0.9.0-beta.1

### BREAKING CHANGES

* Use 0.5.0-beta.6 of OpenTelemetry.Instrumentation.Process
  * **Breaking Change**: Renamed package from `OpenTelemetry.ResourceDetectors.Process`
    to `OpenTelemetry.Resources.Process`.
    ([#1717](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/1717))
  * **Breaking Change**: `ProcessDetector` type is now internal, use `ResourceBuilder`
    extension method `AddProcessDetector` to enable the detector.
    ([#1717](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/1717))
* Use 1.5.0-beta.1 of OpenTelemetry.Resources.AWS
  * **Breaking Change**: Renamed package from `OpenTelemetry.ResourceDetectors.AWS`
    to `OpenTelemetry.Resources.AWS`.
    ([#1839](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/1839))
  * **Breaking Change**: `AWSEBSResourceDetector`, `AWSEC2ResourceDetector`,
  `AWSECSResourceDetector` and `AWSEKSResourceDetector` types are now internal,
  use `ResourceBuilder` extension methods `AddAWSEBSDetector`,
  `AddAWSEC2Detector`, `AddAWSECSDetector`
  and `AddAWSEKSDetector` respectively to enable the detectors.
    ([#1839](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/1839))
  * **Breaking Change**: Renamed EventSource
  from `OpenTelemetry-ResourceDetectors-AWS`
  to `OpenTelemetry-Resources-AWS`.
    ([#1839](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/1839))
* Use 1.0.0-beta.8 of OpenTelemetry.Resources.Azure
  * **Breaking Change**: Renamed method from `AddAppServiceDetector`
    to `AddAzureAppServiceDetector`.
    ([#1883](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/1883))
  * Updated OpenTelemetry core component version(s) to `1.9.0`.
    ([#1888](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/1888))
  * **Breaking Change**: Renamed package from `OpenTelemetry.ResourceDetectors.Azure`
  to `OpenTelemetry.Resources.Azure`.
  ([#1840](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/1840))
  * **Breaking Change**: `AppServiceResourceDetector` type is now internal,
    use `ResourceBuilder` extension method `AddAppServiceDetector` to enable the
    detector.
    ([#1840](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/1840))
  * **Breaking Change**: `AzureVMResourceDetector` type is now internal, use `ResourceBuilder`
    extension method `AddAzureVMResourceDetector` to enable the detector.
    ([#1840](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/1840))
  * **Breaking Change**: `AzureContainerAppsResourceDetector` type is now
    internal, use `ResourceBuilder` extension method `AddAzureContainerAppsResourceDetector`
    to enable the detector.
    ([#1840](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/1840))
* Use 1.0.0-beta.9 of OpenTelemetry.Resources.Container
  * Updated OpenTelemetry core component version(s) to `1.9.0`.
    ([#1888](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/1888))
  * **Breaking Change**: Renamed package from `OpenTelemetry.ResourceDetectors.Container`
    to `OpenTelemetry.Resources.Container`.
    ([#1849](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/1849))
  * **Breaking Change**: `ContainerResourceDetector` type is now internal,
  use `ResourceBuilder` extension method `AddContainerDetector`
  to enable the detector.
    ([#1849](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/1849))
  * **Breaking Change**: Renamed EventSource
  from `OpenTelemetry-ResourceDetectors-Container`
  to `OpenTelemetry-Resources-Container`.
    ([#1849](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/1849))
* Use 0.1.0-beta.2 of OpenTelemetry.Resources.Host
    ([#1888](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/1888))
  * **Breaking Change**: Renamed package from `OpenTelemetry.ResourceDetectors.Host`
    to `OpenTelemetry.Resources.Host`.
    ([#1820](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/1820))
  * **Breaking Change**: `HostDetector` type is now internal, use `ResourceBuilder`
    extension method `AddHostDetector` to enable the detector.
    ([#1820](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/1820))
* Use 0.1.0-beta.2 of OpenTelemetry.Resources.Process
  * Updated OpenTelemetry core component version(s) to `1.9.0`.
    ([#1888](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/1888))
  * **Breaking Change**: Renamed package from `OpenTelemetry.ResourceDetectors.Process`
  to `OpenTelemetry.Resources.Process`.
  ([#1717](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/1717))
  * **Breaking Change**: `ProcessDetector` type is now internal, use `ResourceBuilder`
  extension method `AddProcessDetector` to enable the detector.
  ([#1717](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/1717))
* Use 0.1.0-beta.2 of OpenTelemetry.Resources.ProcessRuntime
  * **Breaking Change**: Renamed package from `OpenTelemetry.ResourceDetectors.ProcessRuntime`
    to `OpenTelemetry.Resources.ProcessRuntime`.
    ([#1767](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/1767))
  * **Breaking Change**: `ProcessRuntimeDetector` type is now internal, use `ResourceBuilder`
    extension method `AddProcessRuntimeDetector` to enable the detector.
    ([#1767](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/1767))

### Bug Fixes

* Use 1.9.0 of OpenTelemetry
  * Fixed a race condition for the experimental MetricPoint reclaim scenario
    (enabled via `OTEL_DOTNET_EXPERIMENTAL_METRICS_RECLAIM_UNUSED_METRIC_POINTS`)
    which could have led to a measurement being dropped.
    ([#5546](https://github.com/open-telemetry/opentelemetry-dotnet/pull/5546))
  * Fixed the nullable annotations for the `SamplingResult` constructors
    to allow `null` being supplied as `attributes` or `traceStateString`
    which has always been supported.
    ([#5614](https://github.com/open-telemetry/opentelemetry-dotnet/pull/5614))
* Use 1.0.0-rc.6 of OpenTelemetry.Instrumentation.Owin
  * Massive memory leak in OwinInstrumentationMetrics addressed.
    Made both Meter and Histogram singletons.
    ([#1655](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/1655))
* Use 1.9.0-beta.1 of OpenTelemetry.Instrumentation.StackExchangeRedis
  * Update `StackExchange.Redis` version to `2.6.122`, resolving warnings about
    [CVE-2021-24112](https://github.com/advisories/GHSA-rxg9-xrhp-64gj).
    ([#1961](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/1961))

### New features

* Use 1.9.0 of OpenTelemetry.Exporter.OpenTelemetryProtocol
  * `User-Agent` header format changed from
    `OTel-OTLP-Exporter-Dotnet/{NuGet Package Version}+{Commit Hash}`
    to `OTel-OTLP-Exporter-Dotnet/{NuGet Package Version}`.
    ([#5528](https://github.com/open-telemetry/opentelemetry-dotnet/pull/5528))
  * Implementation of [OTLP
    specification](https://github.com/open-telemetry/opentelemetry-proto/blob/v1.2.0/opentelemetry/proto/trace/v1/trace.proto#L112-L133)
    for propagating `Span` and `SpanLink` flags containing W3C trace flags and
    `parent_is_remote` information.
    ([#5563](https://github.com/open-telemetry/opentelemetry-dotnet/pull/5563))
* Use 1.9.0 of OpenTelemetry.Extensions.Hosting
* Use 1.9.0-beta.1 of OpenTelemetry.Instrumentation.AspNet
  * Updated OpenTelemetry core component version(s) to `1.9.0`.
    ([#1888](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/1888))
* Use 1.9.0 of OpenTelemetry.Instrumentation.AspNetCore
  * Updated OpenTelemetry core component version(s) to `1.9.0`.
    ([#1888](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/1888))
* Use 1.1.0-beta.4 of OpenTelemetry.Instrumentation.AWS
* Use 1.3.0-beta.1 of OpenTelemetry.Instrumentation.AWSLambda
* Use 1.0.0-beta.12 of OpenTelemetry.Instrumentation.EntityFrameworkCore
  * Updated OpenTelemetry core component version(s) to `1.9.0`.
    ([#1888](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/1888))
* Use 1.9.0-beta.1 of OpenTelemetry.Instrumentation.GrpcNetClient
  * Updated OpenTelemetry core component version(s) to `1.9.0`.
    ([#1888](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/1888))
* Use 1.6.0-beta.1 of OpenTelemetry.Instrumentation.Hangfire
* Use 1.9.0 of OpenTelemetry.Instrumentation.Http
  * Updated OpenTelemetry core component version(s) to `1.9.0`.
    ([#1888](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/1888))
* Use 0.5.0-beta.6 of OpenTelemetry.Instrumentation.Process
  * Updated OpenTelemetry core component version(s) to `1.9.0`.
    ([#1888](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/1888))
* Use 1.0.0-beta.3 of OpenTelemetry.Instrumentation.Quartz
* Use 1.9.0 of OpenTelemetry.Instrumentation.Runtime
  * Updated OpenTelemetry core component version(s) to `1.9.0`.
    ([#1888](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/1888))
* Use 1.9.0-beta.1 of OpenTelemetry.Instrumentation.StackExchangeRedis
  * Updated OpenTelemetry core component version(s) to `1.9.0`.
    ([#1888](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/1888))
  * Add support for instrumenting `IConnectionMultiplexer`
    which is added with service key.
    ([#1885](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/1885))
* Use 1.9.0-beta.1 of OpenTelemetry.Instrumentation.SqlClient
  * Updated OpenTelemetry core component version(s) to `1.9.0`.
    ([#1888](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/1888))
* Use 1.0.0-rc.17 of OpenTelemetry.Instrumentation.Wcf
  * Updated OpenTelemetry core component version(s) to `1.9.0`.
    ([#1888](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/1888))
* Use 1.5.0-beta.1 of OpenTelemetry.Resources.AWS
  * Implement support for cloud.{account.id,availability_zone,region} attributes
    in AWS ECS detector.
    ([#1552](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/1552))
  * Implement support for `cloud.resource_id` attribute in AWS ECS detector.
    ([#1576](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/1576))
  * Update OpenTelemetry SDK version to `1.8.1`.
    ([#1668](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/1668))
* Use 1.0.0-beta.9 of OpenTelemetry.Resources.Container
  * Updated OpenTelemetry core component version(s) to `1.9.0`.
    ([#1888](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/1888))
* Use 0.1.0-beta.2 of OpenTelemetry.Resources.Host
  * Updated OpenTelemetry core component version(s) to `1.9.0`.
    ([#1888](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/1888))
  * Adds support for `host.id` resource attribute on non-containerized systems.
  `host.id` will be set per [semantic convention rules](https://github.com/open-telemetry/semantic-conventions/blob/v1.24.0/docs/resource/host.md)
    ([#1631](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/1631))
* Use 0.1.0-beta.2 of OpenTelemetry.Resources.Process
  * Updated OpenTelemetry core component version(s) to `1.9.0`.
    ([#1888](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/1888))
  * Updated OpenTelemetry core component version(s) to `1.9.0`.
    ([#1888](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/1888))

## 0.8.2-beta.1

### Bug Fixes

* Use 8.0.4 of System.Text.Json to remediate CVE-2024-30105
  ([#102](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/102))

## 0.8.1-beta.1

### BREAKING CHANGES

* Use 1.8.1 of OpenTelemetry.Instrumentation.Http
  * **Breaking Change**: Fixed tracing instrumentation so that by default any
  values detected in the query string component of requests are replaced with
  the text `Redacted` when building the `url.full` tag. For example,
  `?key1=value1&key2=value2` becomes `?key1=Redacted&key2=Redacted`. You can
  disable this redaction by setting the environment variable
  `OTEL_DOTNET_EXPERIMENTAL_HTTPCLIENT_DISABLE_URL_QUERY_REDACTION` to `true`.
  ([#5532](https://github.com/open-telemetry/opentelemetry-dotnet/pull/5532))

* Use 1.8.1 of OpenTelemetry.Instrumentation.AspNetCore
  * **Breaking Change**: Fixed tracing instrumentation so that by default any
  values detected in the query string component of requests are replaced with
  the text `Redacted` when building the `url.full` tag. For example,
  `?key1=value1&key2=value2` becomes `?key1=Redacted&key2=Redacted`. You can
  disable this redaction by setting the environment variable
  `OTEL_DOTNET_EXPERIMENTAL_HTTPCLIENT_DISABLE_URL_QUERY_REDACTION` to `true`.
  ([#5532](https://github.com/open-telemetry/opentelemetry-dotnet/pull/5532))

### Bug Fixes

* Use 1.8.1 of OpenTelemetry
  * Fixed an issue in Logging where unwanted objects (processors, exporters, etc.)
  could be created inside delegates automatically executed by the Options API
  during configuration reload.
  ([#5514](https://github.com/open-telemetry/opentelemetry-dotnet/pull/5514))
  * Include changes from the following versions:
    * [1.8.0](https://github.com/open-telemetry/opentelemetry-dotnet/releases/tag/core-1.8.0)

* Use 1.8.1 of OpenTelemetry.Exporter.OpenTelemetryProtocol
  * Fix native AoT warnings in `OpenTelemetry.Exporter.OpenTelemetryProtocol`.
  ([#5520](https://github.com/open-telemetry/opentelemetry-dotnet/pull/5520))

* Use 1.8.1 of OpenTelemetry.Instrumentation.AspNetCore
  * Includes fixes from [1.8.0](https://github.com/open-telemetry/opentelemetry-dotnet/releases/tag/Instrumentation.AspNetCore-1.8.0)

* Use 1.8.1 of OpenTelemetry.Instrumentation.Http
  * Includes fixes from [1.8.0](https://github.com/open-telemetry/opentelemetry-dotnet/releases/tag/Instrumentation.Http-1.8.0)

### New features

* Use 1.8.0 of OpenTelemetry.Exporter.Console
  * Added support for `ActivitySource.Version` property. ([#5472](https://github.com/open-telemetry/opentelemetry-dotnet/pull/5472))

* Use 1.8.0-beta.1 of OpenTelemetry.Instrumentation.GrpcNetClient

* Use 1.8.0 of OpenTelemetry.Instrumentation.Runtime
  * `Meter.Version` is set to NuGet package version. ([#1624](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/1624))
  * Update `OpenTelemetry.Api` to `1.8.0`. ([#1624](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/1624))

* Use 1.8.0-beta.1 of OpenTelemetry.Instrumentation.SqlClient

* Use 0.5.0-beta.5 of OpenTelemetry.Instrumentation.Process
  * `Meter.Version` is set to NuGet package version. ([#1624](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/1624))
  * Update `OpenTelemetry.Api` to `1.8.0`. ([#1624](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/1624))

* Use 1.0.0-beta.6 of OpenTelemetry.ResourceDetectors.Azure
  * Update `OpenTelemetry.Api` to `1.8.0`. ([#1635](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/1635))

* Use 0.1.0-alpha.3 of OpenTelemetry.ResourceDetectors.Host
  * Update `OpenTelemetry.Api` to `1.8.0`. ([#1635](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/1635))

* Use 0.1.0-alpha.3 of OpenTelemetry.ResourceDetectors.ProcessRuntime
  * Update `OpenTelemetry.Api` to `1.8.0`. ([#1635](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/1635))

## 0.7.0-beta.4

### Bug fixes

* Use 1.7.1 of ASP.NET Core instrumentation.
  * Fixed issue
  [#4466](https://github.com/open-telemetry/opentelemetry-dotnet/issues/4466)
  where the activity instance returned by `Activity.Current` was different than
  instance obtained from `IHttpActivityFeature.Activity`.
  ([#5136](https://github.com/open-telemetry/opentelemetry-dotnet/pull/5136))

  * Fixed an issue where the `http.route` attribute was not set on either the
  `Activity` or `http.server.request.duration` metric generated from a
  request when an exception handling middleware is invoked. One caveat is that
  this fix does not address the problem for the `http.server.request.duration`
  metric when running ASP.NET Core 8. ASP.NET Core 8 contains an equivalent fix
  which should ship in version 8.0.2
  (see: [dotnet/aspnetcore#52652](https://github.com/dotnet/aspnetcore/pull/52652)).
  ([#5135](https://github.com/open-telemetry/opentelemetry-dotnet/pull/5135))

  * Fixes scenario when the `net6.0` target of this library is loaded into a
  .NET 7+ process and the instrumentation does not behave as expected. This
  is an unusual scenario that does not affect users consuming this package
  normally. This fix is primarily to support the
  [opentelemetry-dotnet-instrumentation](https://github.com/open-telemetry/opentelemetry-dotnet/pull/5252)
  project.
  ([#5252](https://github.com/open-telemetry/opentelemetry-dotnet/pull/5252))

* Use 1.7.1 of HTTP instrumentation.
  * .NET Framework - fix description for `http.client.request.duration` metric.
  ([#5234](https://github.com/open-telemetry/opentelemetry-dotnet/pull/5234))

### New features

* [#81](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/81)
  Adds a .NET 8 test project and integrates it into the OATS test matrix.
* [#85](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/85)
  Adds resource detectors for Azure, host, process, process runtime, and
  container resource attributes.
* [#87](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/87)
  Add a new `OtlpExporter` class supporting specifying OTLP protocol, endpoint,
  and header
* Use 1.7.1 of Runtime instrumentation.
  * Update `OpenTelemetry.Api` to `1.7.0`.
  ([#1486](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/pull/1486))

### Deprecation

* [#87](https://github.com/grafana/grafana-opentelemetry-dotnet/pull/87)
  Deprecate use of `GRAFANA_CLOUD_*` environment variables in code and documentation

  The use of `CloudOtlpExporter` and `GRAFANA_CLOUD_*` environment variables is
  deprecated. Instead use `OtlpExporter` for code-level configuration, and
  `OTEL_EXPORTER_OTLP_PROTOCOL`, `OTEL_EXPORTER_OTLP_ENDPOINT`, and
  `OTEL_EXPORTER_OTLP_HEADERS` for configuration via environment variables.

## 0.7.0-beta.3

### Bug fixes

* Sets `OTEL_DOTNET_EXPERIMENTAL_ASPNETCORE_ENABLE_GRPC_INSTRUMENTATION`
  to `true` when enabling tracing. [gRPC instrumentation is experimental](https://github.com/open-telemetry/opentelemetry-dotnet/releases/tag/Instrumentation.AspNetCore-1.6.0),
  while HTTP is stable.

## 0.7.0-beta.2

### Bug fixes

* [#71](https://github.com/grafana/grafana-opentelemetry-dotnet/issues/71):
  Lazy-loading of ASP.NET Core instrumentation was broken. This was fixed by
  updateing changed class names of ASP.NET Core instrumentation library
  extension classes.

## 0.7.0-beta.1

### BREAKING CHANGES

* Use 1.7.0 of ASP.NET Core instrumentation.
  * Removes support for `OTEL_SEMCONV_STABILITY_OPT_IN`.
    [Instrumentation will only emit stable conventions](https://github.com/open-telemetry/semantic-conventions/tree/v1.23.0/docs/http).
  * Defaults `OTEL_DOTNET_EXPERIMENTAL_ASPNETCORE_ENABLE_GRPC_INSTRUMENTATION`
    to `true`. [gRPC instrumentation is experimental](https://github.com/open-telemetry/opentelemetry-dotnet/releases/tag/Instrumentation.AspNetCore-1.6.0),
    while HTTP is stable.
* Use 1.7.0 of HTTP instrumentation.
  * [`http.user_agent` Activity tag removed from HTTP instrumentation](https://github.com/open-telemetry/opentelemetry-dotnet/releases/tag/1.6.0-rc.1).
  * Removes support for `OTEL_SEMCONV_STABILITY_OPT_IN`.
    [Instrumentation will only emit stable conventions](https://github.com/open-telemetry/semantic-conventions/tree/v1.23.0/docs/http).

### New features

* [Use 1.7.0 of upstream SDK](https://github.com/open-telemetry/opentelemetry-dotnet/releases/tag/Instrumentation.AspNetCore-1.7.0).

## 0.6.0-beta.3

### Bug fixes

* [#65](https://github.com/grafana/grafana-opentelemetry-dotnet/issues/65):
  Using the distribution broke self-contained applications. This has been fixed
  by using a different way to determine the distribution version.
* [#64](https://github.com/grafana/grafana-opentelemetry-dotnet/issues/64): The
  version in `telemetry.distro.version` contained a trailing commit hash. This
  commit hash is removed now before populating the attribute.

## 0.6.0-beta.2

### New features

* Use 1.6.0-beta.3 of upstream instrumentation libraries.
* Allow specifying custom resource attributes via `GrafanaOpenTelemetrySettings`.
* Run unit tests on .NET 8.
* Use libraries released with .NET 8.
* Improve accuracy of resource attributes `telemetry.distro.name` and `telemetry.distro.version`.

### Bug fixes

* Make unit tests runnable for non-net462 targets.

## 0.6.0-beta.1

Released 2023-11-09

* Initial public preview release
