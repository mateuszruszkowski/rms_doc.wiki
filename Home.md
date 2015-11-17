How to set default dashboard to users
[https://community.sugarcrm.com/thread/24511](https://community.sugarcrm.com/thread/24511)

For those who need this solution now and in future! What i did was in my Logic hook that i created specifically for the scenario i explained above i just soft deleted the DEFAULT_DASHBOARD.
here is my code

`$sql2 = "UPDATE dashboards SET deleted = '1' WHERE assigned_user_id = '{$bean->id}' && name LIKE '%LBL_DEFAULT_DASHBOARD_TITLE%'";  $bean->db->query($sql2, true);`
