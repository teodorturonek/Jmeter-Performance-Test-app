# Exercise 1: Explore the app

**Before you start:** Open Docker Desktop. In a terminal at the root of the training repo, run `docker compose up --build`. Leave it running, open [http://localhost](http://localhost), and launch JMeter. You don't need any pre-made `.jmx` files or CSV downloads for these exercises.

1. Log in to the local training app with `user1` / `password1`.
2. Open your browser's **Developer Tools > Network** tab. Search for `TASK-001` and watch for a request to `/api/tasks/search`.
3. Create a practice task, edit it, then delete the task you just created. Watch the requests appear in the Network tab.
4. Open [Swagger](http://localhost/api-docs). Expand **GET /health**, click **Try it out > Execute**, and look for **200** and `{"status":"ok"}`. This is the request you'll build in [Exercise 2](./02-first-jmeter-test.md).
