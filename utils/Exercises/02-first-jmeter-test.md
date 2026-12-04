# Exercise 2: Build your first JMeter test

**Before you start:** Keep the local app running from [Exercise 1](./01-explore-the-app.md).

1. In JMeter, go to **File > New**. Right-click **Test Plan > Add > Threads (Users) > Thread Group**. Set **Number of Threads = 1**, **Ramp-up = 1**, and **Loop Count = 1**.
2. Right-click the **Thread Group > Add > Sampler > HTTP Request**. Set **Protocol** to `http`, **Server Name** to `localhost`, **Port** to `80`, **Method** to `GET`, and **Path** to `/health`.
3. Right-click the **HTTP Request > Add > Assertions > Response Assertion**. Select **Response Code** and **Equals**, then click **Add** and enter `200`.
4. Right-click the **Thread Group > Add > Listener > View Results Tree**. Save the plan as `exercise-2.jmx`, then click the green **Start** triangle. Open **View Results Tree**: you should see **one green request**.

Keep the plan for [Exercise 3](./03-complete-api-workflow.md).
