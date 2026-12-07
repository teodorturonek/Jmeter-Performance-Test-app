# Exercise 4: Run two types of users at the same time

**Before you start:** Open the working plan from [Exercise 3](./03-complete-api-workflow.md). Keep the local app running.

1. Use **File > Save Test Plan As** to save `exercise-4.jmx` beside `exercise-3.jmx` and `readers.csv`. Right-click the **Thread Group > Duplicate**. Do this **before** removing any requests so both groups get the working login setup.
2. Rename the first group **Readers**. Set **6 users, 15 seconds ramp-up, 3 loops**. Keep `readers.csv`, keep the search request, and add `GET /api/tasks` before search inside **Tasks**. Remove the create, update, and delete requests from this group.
3. Rename the second group **Task Managers**. Set **4 users, 15 seconds ramp-up, 3 loops**. Remove search and keep create, update, and delete. Create `managers.csv` beside the plan, then change **only this group's** CSV filename to `managers.csv`:

   ```csv
   user7,password7
   user8,password8
   user9,password9
   user10,password10
   ```

4. Click **Test Plan** and make sure **Run Thread Groups consecutively** is **unchecked**. Right-click each group and add **Listener > Aggregate Report**. Save and run.
5. Check **Error %** in both reports and find the slowest request in each group. To see whether more writes slow down reads, increase **Task Managers** from **4 to 8**, keep **Readers** at **6**, clear the old results, and compare the Readers report after the next run.
