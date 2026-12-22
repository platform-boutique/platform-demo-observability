# Alert rules

Alert rules are Grafana-managed rules, provisioned from `grafana/provisioning/alerting/` (one file per service), next to the dashboards.
They read the data source `mimir`.

| Rule | uid | Fires when | Runbook |
|---|---|---|---|
| Checkout - unresolved charge, money may be held | `checkout-unresolved-charge` | `sum(increase(checkout_unclear_charges_total{result="unresolved"}[1h])) > 0`, checked every minute, no waiting time | [checkout-service operations](https://github.com/platform-boutique/app-checkout-service/blob/main/docs/operations.md#runbook), row `CHARGE UNRESOLVED` |

**Unresolved charge.** A charge got no clear answer and `VoidCharge` never answered (payment-service or its database down). The order stays
`PENDING` and money may be held under its key, so a person has to follow up. The counter is set to 0 at start for every `result`, so the first
unresolved charge counts. The rule stays active for one hour after the last one. No data (checkout not running) is not an alert; a failing
query is.

## Not done yet

- **Where the alert goes.** No contact point or notification policy is provisioned, so a firing rule shows in Grafana and goes to Grafana's
  default contact point (e-mail to nobody). Slack or a paging app is on the wishlist (INFRA-PLAN section 14).
- **The cluster.** Grafana is not deployed on the EKS cluster yet. There the rule must be loaded by the one Grafana, once per stack that
  runs checkout (stage and prod; dev sends no telemetry): the rule file names the data source `mimir`, so the data sources of the two stacks
  need either that uid in a Grafana of their own or one copy of the rule per stack (INFRA-PLAN P5-04).

## Testing it locally

With the compose stack running (see [Running the stack](running.md)), open <http://localhost:3000/alerting/list>: the rule is in the
folder `platform-demo`. To make it fire, stop payment-service while orders are placed so that a charge cannot be settled
(`docker compose stop payment-service`, then place an order); the rule turns to *Firing* within a minute or two of the counter going up.
