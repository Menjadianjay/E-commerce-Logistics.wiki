Five cases to work through. Each gives a question, where to look, and a check you can run. Try the case before you open the answer.

> [!NOTE]
> Counts are by order and seller. An order with two sellers counts once for each (97,811 rows from 96,470 distinct orders).

## Case 1: Who causes half of the late orders?

**Look at:** the Action list page, sorted by late orders.

```sql
select min(late_rank) as sellers_for_half
from `<project>.<dataset>.seller_scorecard`
where cumulative_late_share >= 0.5
```

<details><summary>Answer</summary>

**98 of 627 sellers (15.6%).** The top seller (4a3ca931) has 172 late orders out of 1,772, which is 2.63% of all late orders. Sellers rank high mostly because of volume, so also sort by late rate.
</details>

## Case 2: Why is Alagoas the worst state?

**Look at:** click Alagoas on the map, then open Root cause and read the route table.

```sql
select region as route, order_count, late_orders, round(late_rate * 100, 1) as late_pct
from `<project>.<dataset>.region_delay`
where level = 'state_pair' and region like '% -> AL' and not low_sample
order by late_rate desc
```

<details><summary>Answer</summary>

Alagoas has a 21.3% late rate (85 of 399 orders). SP to AL is 23.7% on 257 orders. Most of the worst routes ship from São Paulo to the Northeast, which points at long distance. Check the stage chart: it shows which stage takes the extra days.
</details>

## Case 3: Is it the seller or the carrier?

**Look at:** the handover late share and the carrier days on the Root cause page.

```sql
select seller_label,
       sum(late_flag) as late_orders,
       round(safe_divide(sum(late_handover_flag), sum(late_flag)) * 100, 1) as handover_late_pct
from `<project>.<dataset>.dash_orders`
group by seller_label
order by late_orders desc
limit 10
```

<details><summary>Answer</summary>

Overall, 22.3% of late orders were handed over after the seller's shipping limit, and late orders spend 27.9 days with the carrier against 7.9 for on-time orders, so most of the delay builds up after the handover. A few sellers are the exception. Among the 20 sellers with the most late orders, four handed over late on 30% or more of their late orders (7c67e144, 1025f0e2, 81602554 and 06a2c3af). A table sorted by late orders hides them, so check the handover share too.
</details>

## Case 4: What does a late order cost in review score?

```sql
select segment, order_count, round(avg_review_score, 2) as avg_score
from `<project>.<dataset>.review_delay_gap`
where level = 'days_late_bucket'
order by sort_order
```

<details><summary>Answer</summary>

On-time orders average 4.29 and late orders 2.27, a gap of 2.02 points. One day late already costs 0.56 points, and the drop is steepest in the first week. 62.4% of late orders get one or two stars.
</details>

## Case 5: Why do two counts differ?

```sql
select count(*) as rows_total, count(distinct order_id) as distinct_orders
from `<project>.<dataset>.dash_orders`
```

<details><summary>Answer</summary>

97,811 rows against 96,470 orders. Some orders have more than one seller, and each seller gets a row. This is the same in the scorecard and the dashboard, so the numbers agree with each other.
</details>

## Bonus: make the pipeline fail

1. In `models/marts/_marts.yml`, set `max_value` of the `late_rate` test to `0.01`.
2. Run `airflow dags test ecommerce_pipeline`.
3. `dbt_test` fails, the DAG ends as failed and the alert line is written.
4. Set `max_value` back to `1` and run again.