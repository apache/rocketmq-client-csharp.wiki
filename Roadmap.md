# Plan Overview

Development of RocketMQ-Client C# binding contains two separate stages.

In the first stage, the development will generally focus on core and fundamental features:
1. Publish standard messages
2. Publish FIFO messages
3. Publish timed messages
4. SimpleConsumer
5. Collect and export client-side metrics through OpenTelemetry

In the second stage, the following features are included:
1. MessageListener-based PushConsumer
2. Support tracing to enhance observability
3. Review API consistency with other language bindings
