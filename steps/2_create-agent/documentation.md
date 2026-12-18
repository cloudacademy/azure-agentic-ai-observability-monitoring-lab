### Introduction

In this lab step, you will connect Application Insights to the Foundry project and use the pre-deployed model in the Microsoft Foundry portal to create a simple AI agent. You will define the agent's instructions and interact with it to see how it responds to user queries.

### Instructions

1. Click **Manage** at the top of the page, then select **Project details** under **Manage your account** in the left-hand menu:

    ![](./assets/image-2.png){: style="width:191px"}

    ![](./assets/manageProjectDetails.png){: style="width:214px"}

1. On the project details page, select the **Connections** tab, then click **Add connection**:

    ![](./assets/image-4.png){: style="width:167px"}

    ![](./assets/image-5.png){: style="width:141px"}

    A pop-up with the available resources to connect will be displayed.

    *Note*: If a **One place for all your connections** tour is displayed, click **Skip**. If the **Add connection** button is grayed out, refresh the page.

1. Scroll down to the **Other** section, select **Application Insights**, and click **Continue**:

    ![](./assets/image-6.png){: style="width:600px"}

    In the **Create a new connection** window, select the pre-deployed Application Insights resource from the **Application Insights** drop-down and click **Connect**:

    ![](./assets/image-7.png){: style="width:394px"}

    A warning that you don't have permission to assign the **Monitoring Metrics Publisher** role is displayed. You can safely ignore it because the connection authenticates with an API key.

    *Note*: If you encounter a permission error when clicking **Connect**, wait a minute and refresh the page. It can take up to 10 minutes for access to propagate after starting the lab.

    Once connected, Foundry will begin sending agent traces to Application Insights. The connection will be listed on the **Connections** tab:

    ![](./assets/image-8.png){: style="width:443px"}

1. Click **Build** at the top of the page, select **Catalog** from the left-hand menu, then select the **Models** tab:

    ![](./assets/image-9-1.png){: style="width:212px"}

    ![](./assets/image-9-2.png){: style="width:151px"}

1. In the search bar, type *gpt-5.4-nano*, then select the **gpt-5.4-nano** model from the results:

    ![](assets/gpt-5-nano.png){: style="width:265px"}

    The **gpt-5.4-nano** model overview page is displayed:

    ![](assets/modelOverview.png){: style="width:963px"}

    *Note*: You can ignore the **Model policy status is unavailable** banner for this lab.

    Clicking the **Deploy** button gives you options to preconfigure the model with custom settings before deployment.

    For this lab, the model has already been provisioned so you do not need to deploy one. Click **Deploy** > **chat-model** under **Use an existing deployment**:

    ![](./assets/image-9-7.png){: style="width:331px"}

    The model playground will load.

1. Click **Save as agent** and enter *qa-agent-##* for the **Agent name**, replacing *##* with a unique string if necessary, then click **Create and open playground**:

    ![](./assets/image-9-8.png){: style="width:126px"}

    ![](./assets/image-9-9.png){: style="width:464px"}

    *Note*: If **Save as agent** is grayed out, refresh the page.

    Once completed, the Foundry portal will display the agent playground:

    ![](./assets/image-9-10.png){: style="width:620px"}

    *Note*: If a **Status unavailable** warning is displayed in the chat pane, you can continue. The warning clears once the agent responds to its first message.

1. Enter the following instructions in the **Instructions** pane on the left:

    ```
    You are a helpful assistant.
    Respond clearly and concisely to user questions and requests.
    If you do not know the answer, say so.

    When answering a request:
    1. Think through the solution step by step.
    2. Explain your reasoning briefly.
    3. Then provide the final answer.
    ```

    ![](./assets/image-9-11.png){: style="width:449px"}

1. Click **Save** at the top of the page to save the agent instructions:

    ![](assets/20251229163404.png){: style="width:70px"}

1. Message the agent by entering the following prompt in the **Message the agent...** box at the bottom of the chat pane, then clicking the **Send** button (paper airplane icon):

    ```
    Why would you use dashboards instead of raw logs when monitoring an application?
    ```

    ![](assets/20251229161433.png){: style="width:449px"}

    The agent will respond with a similar answer to the following:

    ![](assets/20251229161353.png){: style="width:435px"}

1. At the bottom of the agent response, the following information is displayed:

    - **Model deployment**: The deployed model name used to generate the response
    - **Response time**: The time taken to generate the response, such as **2s**
    - **Tokens used**: The number of tokens consumed for the request and response
    - **Tool calls**: Any tool calls the agent made, such as **mcp_list_tools** to list the tools available to the agent
    - **Message**: Indicates that the item shown is a chat message response
    - **Traces**: Opens the trace details for the request, where you can inspect the execution flow and related telemetry

    ![](./assets/image-9-13.png){: style="width:323px"}

1. To view evaluation metrics for each response, click the **Metrics** drop-down menu at the top of the chat pane, then select **Task adherence** and **Intent resolution**:

    ![](assets/20251229163820.png){: style="width:395px"}

    The **Task adherence** and **Intent resolution** scores indicate how well the agent followed the instructions and addressed the user's intent. These metrics can be useful for assessing and improving agent performance.

    You can select additional metrics such as **Coherence**, **Fluency**, and **Relevance**, and ask the agent another question to see the updated metrics.

    *Note*: Each evaluation metric increases the number of tokens used which impacts model cost and may be rate-limited.

1. Press *Escape* to close the **Metrics** menu, ensure that only the **Task adherence** and **Intent resolution** metrics are selected, then run another prompt:

    ```
    Plan a 2-day itinerary for a first-time visitor to Seattle with a budget of $200/day.
    ```

    An **AI Quality** score summarizing the selected evaluation metrics is displayed at the bottom of the response:

    ![](assets/aiQuality.png){: style="width:323px"}

    *Note*: If you encounter a rate limit error, wait a minute and try again. Refreshing the page may also help.

### Summary

In this lab step, you created an AI agent using the Microsoft Foundry portal and reviewed its response to a user query.
