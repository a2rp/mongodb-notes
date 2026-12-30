# Chapter 027 - Visualize Data with MongoDB Charts
## Visualize data with MongoDB Charts

Charts turns collection or view data into visualizations and dashboards. A chart uses one data source, while a dashboard groups charts for a report.

### Basic workflow

1. Connect a permitted deployment and select a database collection or view.
2. Create a dashboard for a topic, such as course enrollment.
3. Add a chart and choose its data source.
4. Select a chart type and map fields to visual channels.
5. Add a clear title, verify the values, and save the chart.
6. Set data-source permissions for the intended audience.

For example, a bar chart can compare enrollment counts by course. A time-series line chart can show signups by month when the data includes dates.

### Prepare the data

Simple documents are easier to chart:

~~~javascript
{
  courseCode: "DB101",
  enrolledAt: ISODate("2026-01-12T10:00:00Z"),
  status: "active"
}
~~~

For complex summaries, create a view or an aggregation-backed chart view. Use a pipeline to group enrollment documents by course and month, then map the returned fields into the visualization.

### Access and interpretation

Grant only the data access needed. A dashboard can reveal sensitive fields if its source or sharing permissions are too broad. Label units and time ranges, and do not assume a visual pattern proves causation.

### Exercises - solved

1. **What does a dashboard contain?**  
   **Solution:** One or more charts arranged for a shared reporting purpose.
2. **Why check source permissions before sharing a dashboard?**  
   **Solution:** Viewers may see data fields that were not intended for them.
3. **Which chart suits enrollment trend over time?**  
   **Solution:** A line chart with a date field on the time axis and enrollment count as the value.

### Coding challenge - solved

**Challenge:** Plan a dashboard for a training platform.

**Solution:** Create a course-enrollment data source, add a bar chart of active enrollment by course, add a line chart of new enrollments by month, include a total active learner metric, label date ranges and units, and restrict access to the intended team.

## References

- [MongoDB manual](https://www.mongodb.com/docs/manual/); [MongoDB developer resources](https://www.mongodb.com/docs/)
