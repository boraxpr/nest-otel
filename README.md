# NestJS OpenTelemetry

**Problem:** There is no straightforward auto-instrumentation integration for NestJS. Because NestJS is a TypeScript framework, integrating OpenTelemetry is not always simple.

For example, if you use:

```bash
tsx --import ./instrumentation.ts src/main.ts
```

your NestJS app will not work correctly and APIs will return 500. The OpenTelemetry NestJS core instrumentation wraps controller methods and, when the app is run under tsx, calls them with the wrong `this`. As a result, `this.appService` (and other injected dependencies) are undefined and the handler throws. This happens because the combination of NestJS and OpenTelemetry under tsx causes the app to lose the correct `this` binding.

**Working approach:** Build with Nest, then run the compiled app with Node and load instrumentation first:

```bash
nest build && node --import ./dist/instrumentation.js dist/src/main.js
```

Or, if you're using Node 22+:

```bash
NODE_OPTIONS="--experimental-strip-types --import ./instrumentation.ts" nest start
```

This approach also works.

---

To send OTLP to a collector, change the exporters in `instrumentation.ts` to an OTLP exporter as described in the [OpenTelemetry JS exporters documentation](https://opentelemetry.io/docs/languages/js/exporters/#usage-with-nodejs).
