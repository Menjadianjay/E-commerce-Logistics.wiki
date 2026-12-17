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

**Question:** when an order is late, did the seller hand it over late, or did it get late on the way?

**Look at:** the Root cause page (handover late tile, average days per stage) and the Action list page (the sellers whose handover is the problem).

**Check it with SQL.** First, where do the days go?

```sql
select on_time_or_late,
       round(avg(approval_days), 1) as approval,
       round(avg(seller_dispatch_days), 1) as seller,
       round(avg(carrier_days), 1) as carrier
from `<project>.<dataset>.dash_orders`
group by on_time_or_late
```

Then, which sellers hand over late most often? (At least 20 late orders, so small samples don't mislead.)

```sql
select seller_label,
       sum(late_flag) as late_orders,
       round(safe_divide(sum(late_handover_flag), sum(late_flag)) * 100, 1) as handover_late_pct
from `<project>.<dataset>.dash_orders`
group by seller_label
having sum(late_flag) >= 20
   and safe_divide(sum(late_handover_flag), sum(late_flag)) >= 0.30
order by late_orders desc
```

<details><summary>Answer</summary>

**Mostly the carrier stage, with a small group of sellers as the exception.**

- 22.3% of late orders (1,461 of 6,547) were handed to the carrier after the seller's shipping limit. The other 78% were handed over on time and were still late.
- Late orders take about 23 more days than on-time orders, and about 20 of them are with the carrier (27.9 days against 7.9). The seller stage adds 2.9 (5.4 against 2.5) and approval adds 0.1.
- 12 sellers with at least 20 late orders handed over late on 30% or more of them, for example São Luís-MA (89.2%), Maringá-PR (90.5%) and Foz do Iguaçu-PR (22 of 22). Together they cause 7.6% of all late orders and 21% of all orders handed over late.
- A table sorted by late orders hides them: only one of the 10 sellers with the most late orders (7c67e144, 34.8%) is mainly a seller problem. Check the handover share too.

> [!NOTE]
> This shows where the delay builds up, not why. Carrier days include distance, and the worst states are far from São Paulo, so the data cannot separate a slow carrier from a long route.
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