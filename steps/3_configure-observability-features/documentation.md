### Introduction

In this lab step, you will configure observability features for your AI agent using Application Insights and Log Analytics. You will set up monitoring and alerting to track the performance and health of your AI agent, ensuring that you can effectively evaluate its behavior and make necessary adjustments.

### Instructions

1. Click the **Traces** tab in the **qa-agent-##** view:

    ![](./assets/image-1.png){: style="width:210px"}

    Foundry traces make AI agent behavior visible by showing each step, tool call, and decision an agent takes during execution. This visibility helps teams quickly debug failures, understand why an agent behaved a certain way, and pinpoint performance bottlenecks. By tying outcomes to internal steps, traces turn opaque agent workflows into actionable insights.

    Foundry emits agent traces using OpenTelemetry and sends them to a connected Azure Application Insights resource. Application Insights then stores, queries, visualizes, and correlates these traces with logs, metrics, and errors for end-to-end observability.

1. On the **Traces** tab, you should see a trace for the recent agent execution:

    ![](./assets/image-3.png){: style="width:325px"}

    *Note*: It may take a minute or two for the trace ID to appear but it will eventually show up. Refresh the page if it does not appear.

1. Click the **Trace ID** of the latest trace entry to view detailed information about the agent's response:

    ![](./assets/image-4.png){: style="width:130px"}

    The **Trajectories** view displays a timeline of the agent run, including the agent invocation span, the model chat span, timing, input, and output. This view helps you understand how the response was generated and identify where time was spent or where issues may have occurred.

    ![](./assets/image-5.png){: style="width:620px"}

    In the example above, the agent uses only the language model to generate its response and does not call any external tools. In more complex scenarios, the trace may include additional spans for tool calls, API requests, or other services used by the agent.

    Stepping through the trace spans helps you review the agent run, including the model call, timing, inputs, outputs, and any tool or service calls. This can help you debug issues and understand where the agent’s behavior or performance can be improved.

1. Close the trace view and click the **Monitor** tab at the top of the page:

    ![](./assets/image-6.png){: style="width:205px"}

    The Monitor tab summarizes key operational metrics for your AI agent, such as token usage and estimated cost, along with the status of evaluation features. Further down the page, charts for agent runs, Gen AI errors, token usage, and tool calls help you track the health and performance of your agent over time.

    ![](./assets/image-7.png){: style="width:620px"}

    *Note*: It can take a few minutes for the charts to populate with data. Refresh the page if you do not see any data after a few minutes.

    In addition to monitoring, Foundry also provides automated agent evaluations.

1. Click **Settings** above the metrics dashboard:

    ![](assets/20251230120313.png){: style="width:92px"}

    With an Application Insights resource connected, you can enable automated evaluations for your AI agent. These evaluations use AI models to assess the quality of agent responses based on criteria such as relevance, coherence, and fluency.

    - **Recurring evaluations**: Automatically evaluates a sample of your agent's live traffic at a regular interval (for example, hourly), scoring outputs for quality, safety, or correctness. This provides an always-on signal of agent health and helps catch regressions or drift early.
    - **Scheduled red teaming runs**: Executes adversarial or stress-test scenarios on a schedule to probe safety, robustness, and policy compliance. These runs help uncover edge cases, misuse risks, and failure modes before they appear in real usage.
    - **Evaluation alerts**: Trigger notifications when evaluation scores cross defined thresholds or degrade unexpectedly. Alerts turn evaluation results into actionable signals so teams can respond quickly to quality, safety, or reliability issues.

1. Click **Recurring evaluations** followed by **Create recurring evaluation**:

    ![](assets/createRecurring.png){: style="width:629px"}

    The **Create new evaluation** page is displayed.

1. Click **Next** to leave your agent selected as the target:

    ![](assets/targetAgent.png){: style="width:707px"}

    *Note*: If your agent is not listed, refresh the page and try again.

1. Click **Next** to leave the scope set to **Individual turns** which is suitable for single response agents:

    ![](assets/turnsSelectiong.png){: style="width:959px"}

1. Select **Live traffic** as the **Dataset source**, then click **Next**:

    ![](assets/scheduledEvals.png){: style="width:620px"}

    **Live traffic** continuously evaluates a random sample of new traces generated by your agent. By default, the evaluation runs hourly.

1. Leave the default **Safety** evaluators (**Violence**, **Sexual**, **Self-harm**, and **Hate and unfairness**) selected and click **Next**:

    ![](assets/criteria.png){: style="width:620px"}

    This ensures that the evaluation focuses on safety and avoids having to individually configure other criteria types for simplicity.

1. Enter *eval-safety* as the **Evaluation name** before clicking **Submit**:

    ![](assets/evalSubmit.png){: style="width:485px"}

    *Note*: The Azure AI User role is automatically assigned to the Foundry project managed identity when running the previous lab step's validation check. This is a requirement for recurring evaluations. It may take a few minutes for the role assignment to propagate before enabling evaluations. If you see a warning, you can safely ignore it and proceed.

1. Return to your agent's **Monitor** tab by clicking **Agents** in the left sidebar, selecting your agent, and clicking **Monitor** at the top of the page.

1. Click **Settings** above the metrics dashboard, then click **Evaluation Alerts**:

    ![](assets/evalAlerts.png){: style="width:723px"}

1. Set the toggle slider to enabled:

    ![](./assets/image-9.png){: style="width:500px"}

    The default pass rate and look back time window will suffice for this lab but can be configured based on your specific tolerances in practice.

1. Click **Submit** to save the alert settings.

    An **Alert settings saved successfully** message is displayed.

    You will briefly look at log analytics search rule that is created as a result of enabling evaluation alerts to see how the alerts tie into Log Analytics.

1. Return to your Azure portal browser tab opened to the lab's resource group, and refresh the resources list:

    ![](./assets/image-9-1.png){: style="width:395px"}

    The log search rule beginning with **evalpassrate** was created when you enabled evaluation alerts in Foundry.

1. Click the log search rule to view its details, and expand the **Query** at the bottom:

    ![](./assets/image-9-2.png){: style="width:620px"}

    This shows the Kusto Query Language (KQL) query that runs on the connected Log Analytics workspace to evaluate agent performance and trigger alerts when evaluation scores fall below the defined threshold. Fully understanding the query is out of scope for this lab, but you can see Foundry agents transmit custom events (the `customEvents` table is queried) with the name `gen_ai.evaluation.result` containing evaluation results.

1. Click **View results in Logs** just above the query to open the Log Analytics workspace.

    There won't be any evaluation results yet since you just enabled continuous evaluations, but you can inspect the events that are transmitted.

1. Close the **Queries hub** pop-up and the **New: Agent-powered log analysis** callout if they appear, and click the table icon on the left to view available tables, then click **Run** next to **customEvents**:

    ![](./assets/image-9-3.png){: style="width:323px"}

1. Expand one of the rows and all of its nested properties (**customDimensions** and **internal_properties**) in the results to inspect the full event:

    ![](./assets/image-9-4.png){: style="width:620px"}

    The **gen_ai.evaluation.score.value** and **gen_ai.evaluation.testing_criteria.name** properties are of particular interest, as they contain the evaluation score and the name of the evaluation criteria (e.g., Coherence, Fluency) for each evaluation result transmitted by Foundry.

### Summary

In this lab step, you configured observability features for your AI agent using Application Insights and Log Analytics. You explored how Foundry emits traces to Application Insights, allowing you to visualize and debug agent behavior. You also enabled automated evaluations to continuously assess the quality of agent responses. Finally, you set up evaluation alerts to notify you when agent performance degrades, enabling proactive monitoring.

By completing this lab, you have successfully:

- Reviewed the Microsoft Foundry project and created an AI agent
- Configured observability features using Application Insights and Log Analytics
- Covered monitoring and alerting for an AI agent
