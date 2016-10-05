# Welcome to the SQL-Queries wiki!
select b.payment_gateway_name, 
       (case
	   when b.sr between 60 and 65 then 'LOW'
	   when b.sr <60 then 'HIGH'
	   else 'normal'
	   end ) as severity
	   
	   from (select
        a.payment_gateway_name,
        ((cast(a.success as float)/cast(a.total as float))*100) as sr 
    from
        (select
            payment_gateway_name,
            insert_date,
            sum(is_complete) as success,
            count(order_id) as total 
        from
            fact_payment 
        where
            insert_date = TO_CHAR(CURRENT_DATE,'YYYYMMDD')::INTEGER 
        group by
            1,
            2) as a)as b