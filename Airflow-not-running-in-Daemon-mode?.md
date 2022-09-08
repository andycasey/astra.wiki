See https://stackoverflow.com/questions/46476246/issues-running-airflow-scheduler-as-a-daemon-process

TLDR: 
```
rm $AIRFLOW_HOME/airflow-scheduler.err  $AIRFLOW_HOME/airflow-scheduler.pid
airflow scheduler -D 
```