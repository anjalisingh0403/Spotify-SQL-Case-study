# Spotify-SQL-Case-study


select * from activity;
-- which user installed and purchased the app on the same day 
with cte as (
select user_id, event_date, event_date - (lead(event_date) over(partition by user_id order by event_date desc) )as date_diff 
from activity)
select user_id,event_date from cte
 where date_diff =0;
 
 -- find total active users each day 
 
 select count(distinct user_id), event_date from activity
 where event_name in ('app-installed' or 'app-purchased')
 group by event_date;
 
 
  select count(distinct user_id), event_date from activity
 group by event_date;
 
 -- find total active users each week. 
select count(distinct user_id), week(event_date) as week_day
from activity
group by week_day;
 
 -- datewise no of users who purchased the app same day they installed the app. 
 with cte as (
select user_id, event_date, case when count(distinct event_name) = 2 then user_id else null end as new_user
from activity
group by user_id, event_date )
select event_date, count(new_user) as no_of_users
from cte
group by event_date;

-- percentage of paid users in India,USA and any other should be tagged as others

select * from activity;
with  cte as (
select count(distinct user_id) as no_of_country_users, 
case when country in ('India', 'USA') then country else 'others' end as countries
from activity
where event_name = 'app-purchase'
group by countries ),
total_sum as (
select sum(no_of_country_users) as sum from cte)
select round((no_of_country_users/sum)*100) as percentage, countries from cte, total_sum;

-- among all the users who installed the app on a given day, how many did purchase on the very next day
-- date-wise result 
select * from activity;
with cte as (
select user_id, event_name,
lead(event_name,1) over(partition by user_id order by event_date desc) as lead_events, event_date,
lead(event_date,1) over(partition by user_id order by event_date desc) as lead_date, 
event_date - lead(event_date) over(partition by user_id order by user_id desc) as purchase_day_diff
from activity)
select event_date, count(distinct user_id) as user_counts from cte
where event_name ='app-purchase' and lead_events='app-installed' and timestampdiff(day,lead_date,event_date)=1
group by event_date ;

