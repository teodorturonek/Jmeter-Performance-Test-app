# Exercise 3: Log in, search, and manage a task

**Before you start:** Open the plan you saved in [Exercise 2](./02-first-jmeter-test.md). Keep the local app running.

1. Go to **File > Save Test Plan As** and save `exercise-3.jmx`. Delete the `/health` request. Right-click the **Thread Group > Add > Config Element > HTTP Request Defaults** and enter `http`, `localhost`, and `80` there so all new requests inherit those settings.
2. Create a plain-text file named `readers.csv` beside your `.jmx` file. Paste these lines, with **no header row**:

   ```csv
   user1,password1
   user2,password2
   user3,password3
   user4,password4
   user5,password5
   user6,password6
   ```

   Under the **Thread Group**, add **Config Element > CSV Data Set Config**. Set **Filename** to `readers.csv`, **Variable Names** to `USERNAME,PASSWORD`, **Recycle on EOF** to `True`, and **Sharing mode** to **Current thread group**. Leave **Ignore first line** off.

3. Under the **Thread Group**, add **Config Element > HTTP Header Manager** with `Content-Type` = `application/json`. Then add these two **HTTP Request** samplers, in order:

   | Request | What to set |
   | --- | --- |
   | `GET /api/auth/csrf` | Under the request, add **Post Processors > JSON Extractor**. Set **Names of created variables** to `CSRF_TOKEN` and **JSON Path expressions** to `$.csrfToken`. |
   | `POST /api/auth/login` | In **Body Data**, paste `{"username":"${USERNAME}","password":"${PASSWORD}","csrfToken":"${CSRF_TOKEN}"}`. Add another **JSON Extractor**: variable `AUTH_TOKEN`, path `$.token`. |

4. Below login, add **Logic Controller > Simple Controller** and name it **Tasks**. Under **Tasks**, add an **HTTP Header Manager** with `Authorization` = `Bearer ${AUTH_TOKEN}`. Add these requests **inside Tasks**, in order:

   | Method and path | What to enter |
   | --- | --- |
   | `GET /api/tasks/search` | In **Parameters**, add `q` = `TASK-`. |
   | `POST /api/tasks` | In **Body Data**, paste `{"description":"JMeter practice","due_date":"2026-12-31","status":"active"}`. Add a **JSON Extractor**: variable `NEW_TASK_ID`, path `$.task_id`. |
   | `PUT /api/tasks/${NEW_TASK_ID}` | In **Body Data**, paste `{"description":"JMeter practice updated","due_date":"2026-12-31","status":"completed"}`. |
   | `DELETE /api/tasks/${NEW_TASK_ID}` | Leave the body empty. This deletes only the task created by this run. |

5. Save and run with **1 user and 1 loop** first. In **View Results Tree**, check that **Create** returns `201` and the other requests return `200`. Once that works, set **5 users, 15 seconds ramp-up, 3 loops**, and run again.

Keep the working plan and `readers.csv` for [Exercise 4](./04-mixed-workload.md).
