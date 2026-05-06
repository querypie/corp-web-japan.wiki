# Vercel Runtime Log - Apr 28 through May 5

Date: 2026-05-06 13:05:05 KST
Repo wiki: `querypie/corp-web-japan`
Reference pages:
- [Vercel Runtime Log - Apr 25](Vercel-Runtime-Log---Apr-25)
- [Vercel Runtime Log - Apr 25 through Apr 27](Vercel-Runtime-Log---Apr-25-and-Apr-27)
Product repo main snapshot used for this audit: `916bdfe64ae99e4fc4651a32152724ff250d2b90` (`refactor: extract generic CTA section primitives (#243)`)
Vercel project: `corp-web-japan`

## Scope

- Checked `corp-web-japan` only
- Environment: `production`
- Requested day windows in KST:
  - `2026-04-28 00:00:00` to `2026-04-29 00:00:00`
  - `2026-04-29 00:00:00` to `2026-04-30 00:00:00`
  - `2026-04-30 00:00:00` to `2026-05-01 00:00:00`
  - `2026-05-01 00:00:00` to `2026-05-02 00:00:00`
  - `2026-05-02 00:00:00` to `2026-05-03 00:00:00`
  - `2026-05-03 00:00:00` to `2026-05-04 00:00:00`
  - `2026-05-04 00:00:00` to `2026-05-05 00:00:00`
  - `2026-05-05 00:00:00` to `2026-05-06 00:00:00`
- Focus: non-`200` responses grouped by `(uri, http code)`

## Method and current access limitation

- This audit used the current Vercel request-log backend that the `vercel logs` CLI calls:
  - `https://vercel.com/api/logs/request-logs`
- As of this audit time, direct re-query for the historical windows `2026-04-28` through `2026-05-04` returned:
  - `HTTP 400 {"name":"ExceedsBillingLimitError"}`
- The same `ExceedsBillingLimitError` also appeared for short sub-windows that ended before the currently accessible range.
- Because of that platform-side restriction, the full Apr 28 through May 5 period cannot be recomputed today as one exact whole-period aggregate from live Vercel Runtime Logs.
- The only directly retrievable requested day window during this audit was the full KST day:
  - `2026-05-05 00:00:00` to `2026-05-06 00:00:00`
- Therefore this page separates:
  1. requested days that are currently not re-queryable from Vercel
  2. the one fully retrievable day window, May 5
- For May 5:
  - the general status mix and `307` aggregation are treated as sampled runtime-log evidence because bounded CLI queries still plateau on repeated rows
  - the `404` aggregation below is exact for the accessible May 5 day window because the direct request-log API returned all `404` rows in a single page with `hasMoreRows = false`
  - `5xx` was checked through direct status-filter queries and no results were returned

## Executive summary

- A full exact Apr 28 through May 5 aggregate could not be rebuilt from live Vercel Runtime Logs on 2026-05-06 because historical windows before May 5 were blocked by `ExceedsBillingLimitError`.
- Within the currently accessible requested day window, May 5 shows no sampled `5xx` responses.
- May 5 non-`200` traffic is dominated by `307` redirect behavior, not runtime server errors.
- The exact May 5 `404` set is relatively small and is mostly made of:
  - WordPress / PHP probe traffic
  - pricing-path misses
  - a small number of content-looking stale inbound paths
- The bounded May 5 `307` sample is dominated by redirect-style paths such as:
  - `/solutions/aip/integrations`
  - `/solutions/acp/integrations`
  - `/plans`
  - `/company/news`
- Operationally, the currently visible problem story remains `307` / `404` classification, not `5xx` instability.

## Requested day-by-day status

| Day | Window (KST) | Re-query status on 2026-05-06 | General status mix | Non-200 aggregation status | Notes |
| --- | --- | --- | --- | --- | --- |
| Mon Apr 28 | `00:00`-`24:00` | blocked | unavailable | unavailable | direct request-log query returned `ExceedsBillingLimitError` |
| Tue Apr 29 | `00:00`-`24:00` | blocked | unavailable | unavailable | direct request-log query returned `ExceedsBillingLimitError` |
| Wed Apr 30 | `00:00`-`24:00` | blocked | unavailable | unavailable | direct request-log query returned `ExceedsBillingLimitError` |
| Thu May 1 | `00:00`-`24:00` | blocked | unavailable | unavailable | direct request-log query returned `ExceedsBillingLimitError` |
| Fri May 2 | `00:00`-`24:00` | blocked | unavailable | unavailable | direct request-log query returned `ExceedsBillingLimitError` |
| Sat May 3 | `00:00`-`24:00` | blocked | unavailable | unavailable | direct request-log query returned `ExceedsBillingLimitError` |
| Sun May 4 | `00:00`-`24:00` | blocked | unavailable | unavailable | direct request-log query returned `ExceedsBillingLimitError` |
| Mon May 5 | `00:00`-`24:00` | available | sampled: `200: 13`, `307: 33`, `404: 4` | `404` exact, `307` sampled, `5xx: 0` observed | only requested day window that was fully retrievable during this audit |

## Whole-period aggregation status for Apr 28 through May 5

The requested whole-period aggregate cannot be stated as an exact or even complete sampled total at this time, because 7 of the 8 requested day windows were not re-queryable from the current Vercel request-log backend.

Current audit judgment:
- exact whole-period non-`200` aggregate: unavailable
- complete sampled whole-period non-`200` aggregate: unavailable
- currently recoverable requested-window data: May 5 only

## May 5 status checks

### May 5 general sampled status mix

Sampled May 5 general deduped snapshot from bounded runtime-log query:
- `200`: 13
- `307`: 33
- `404`: 4
- `304`: 0 observed in the checked direct status-filter query
- `5xx`: 0 observed in the checked direct status-filter queries

Interpretation:
- the accessible May 5 day window is redirect-heavy
- no current sampled sign of runtime server-error instability was found in that window

## May 5 non-200 aggregation by `(uri, http code)`

### A. Exact May 5 `404` aggregation

Exact May 5 `404` rows returned by the direct request-log API:
- `(/wp-admin/install.php, 404)`: 11
- `(/pricing, 404)`: 2
- `(/wp-json/wp/v2/posts, 404)`: 2
- `(/en-us/pricing, 404)`: 1
- `(/en/pricing, 404)`: 1
- `(/our-pricing, 404)`: 1
- `(/plans-and-pricing, 404)`: 1
- `(/pricing-plans, 404)`: 1
- `(/ko, 404)`: 1
- `(/wp-content/txets.php, 404)`: 1
- `(/txets.php, 404)`: 1
- `(/resources/discover/whitepapers/16/next-step-mcp-pam, 404)`: 1
- `(/resources/discover/whitepapers/15/redefining-pam-for-the-mcp-era, 404)`: 1
- `(/phpinfo, 404)`: 1
- `(/test.php, 404)`: 1
- `(/pinfo.php, 404)`: 1
- `(/pi.php, 404)`: 1
- `(/i.php, 404)`: 1
- `(/php.php, 404)`: 1
- `(/info.php, 404)`: 1
- `(/phpinfo.php, 404)`: 1
- `(/.env/.env.local/.env.production/.env.staging/.env.development/.env.test/.env.remote/.env.bak/.env.backup/.env.save/.env.old/.env.sample/.env.example/.env.dev/.env.prod/.env.stage/.env.ci/.env.docker/.env.live/.env.preprod/.env.uat/.env.dist/.env.swp/.env~/.env1/.env2/.env_copy/.env.txt/.env.json/.env.yaml/.env.yml/app/.env/apps/.env/api/.env/web/.env/site/.env/public/.env/admin/.env/backend/.env/server/.env/frontend/.env/src/.env/core/.env/core/app/.env/config/.env/private/.env/application/.env/bootstrap/.env/database/.env/storage/.env/var/www/.env/var/www/html/.env/current/.env/release/.env/releases/.env/shared/.env/deploy/.env/build/.env/dist/.env/public_html/.env/htdocs/.env/www/.env/html/.env/live/.env/prod/.env/dev/.env/staging/.env/opt/.env/laravel/.env/symfony/.env/wordpress/.env/wp/.env/cms/.env/drupal/.env/joomla/.env/magento/.env/shopify/.env/prestashop/.env/codeigniter/.env/cakephp/.env/zend/.env/yii/.env/laravel5/.env/v1/.env/v2/.env/v3/.env/api/v1/.env/api/v2/.env/rest/.env/graphql/.env/gateway/.env/microservice/.env/service/.env/api/v3/.env/api/dev/.env/api/staging/.env/vendor/.env/lib/.env/resources/.env/assets/.env/uploads/.env/internal/.env/tools/.env/scripts/.env/bin/.env/sbin/.env/local/.env/portal/.env/dashboard/.env/panel/.env/crm/.env/erp/.env/shop/.env/store/.env/saas/.env/client/.env/project/.env/admin-panel/.env/control-panel/.env/user-panel/.env/node/.env/express/.env/next/.env/nuxt/.env/nest/.env/react/.env/vue/.env/angular/.env/svelte/.env/vite/.env/backup/.env/backups/.env/old/.env/tmp/.env/temp/.env/lab/.env/cronlab/.env/cron/.env/en/.env/administrator/.env/psnlink/.env/exapi/.env/sitemaps/.env/.env.backup1/.env.backup2/logs/.env/cache/.env/mailer/.env/mail/.env/email/.env/smtp/.env/mailing/.env/notifications/.env/notify/.env/sender/.env/campaign/.env/newsletter/.env/ses/.env/sendgrid/.env/sparkpost/.env/postmark/.env/mailgun/.env/mandrill/.env/mailjet/.env/brevo/.env/transactional/.env/bulk/.env/aws/.env/azure/.env/gcp/.env/cloud/.env/infrastructure/.env/docker/.env/k8s/.env/kubernetes/.env/terraform/.env/ansible/.env/.git/.env/ci/.env/cd/.env/jenkins/.env/gitlab/.env/github/.env/actions/.env/circleci/.env/travis/.env/buildkite/.env/mysql/.env/postgres/.env/mongodb/.env/redis/.env/elasticsearch/.env/rabbitmq/.env/kafka/.env/queue/.env/worker/.env/job/.env/test/.env/qa/.env/preview/.env/beta/.env/uat/.env/stage/.env/development/.env/production/.env/config/app/.env, 404)`: 1
- `(/, 404)`: 1
- `(/.git/config, 404)`: 1
- `(/vendor/phpunit/phpunit/phpunit.xsd, 404)`: 1
- `(/xmlrpc.php, 404)`: 1

How to read this set:
- the `404` side is still largely scanner/probe noise
- the actionable non-scanner cluster is the pricing family:
  - `/pricing`
  - `/en-us/pricing`
  - `/en/pricing`
  - `/our-pricing`
  - `/plans-and-pricing`
  - `/pricing-plans`
- there are also two content-looking stale inbound paths under `/resources/discover/whitepapers/...`

### B. Sampled May 5 `307` aggregation

Bounded sampled May 5 `307` aggregation from a `--status-code 307 --limit 1000` runtime-log query after dedupe by log `id`:
- `(/solutions/aip/integrations, 307)`: 9
- `(/solutions/acp/integrations, 307)`: 6
- `(/plans, 307)`: 6
- `(/company/news, 307)`: 3
- `(/features/demo, 307)`: 2
- `(/features/documentation/blog/10/customer-centric-tpm-life, 307)`: 2
- `(/features/documentation/white-paper/24/ai-tranformation-japan, 307)`: 2
- `(/features/demo/webinars/5/ztna-security-prisma-access, 307)`: 1
- `(/features/documentation/white-paper/17/mcp-security-threats, 307)`: 1
- `(/features/documentation/blog/9, 307)`: 1
- `(/features/documentation/blog/9/penetration-testing-standard, 307)`: 1
- `(/features/documentation/blog/8/secure-login-token-management, 307)`: 1
- `(/features/documentation/blog/8, 307)`: 1
- `(/certifications, 307)`: 1
- `(/services/fde, 307)`: 1
- `(/features/demo/use-cases/25/portfolio-insight-ai-agent, 307)`: 1
- `(/features/demo/acp-features/1/integrating-querypie-with-redash, 307)`: 1
- `(/ja/company/contact-us, 307)`: 1
- `(/features/documentation/blog/25/terrasky-mitoco-buddy, 307)`: 1
- `(/ja/features/documentation/blog/25/terrasky-mitoco-buddy, 307)`: 1
- `(/features/documentation/white-paper/5/preventing-command-bypass, 307)`: 1
- `(/ja/features/documentation/white-paper/14/reverse-tunneling-jumphost-solution, 307)`: 1
- `(/company/about-us, 307)`: 1
- `(/ja/features/documentation/blog/10/customer-centric-tpm-life, 307)`: 1
- `(/features/documentation/aip-introduction-download, 307)`: 1
- `(/ko/features/demo, 307)`: 1
- `(/whitepapers/15/cyberark.com, 307)`: 1

Additional lower-bound evidence from direct request-log API pagination:
- a direct `statusCode=307` request-log crawl advanced through page `120`
- each page returned `50` rows
- `hasMoreRows` was still `true` at that point
- therefore the accessible May 5 window contains at least `6,050` `307` rows
- the crawl was intentionally stopped before completion, so no exact full-day `307` total is claimed here

Interpretation:
- in the accessible May 5 window, `307` remains the dominant non-`200` class
- the highest repeated sampled `307` paths are navigation / redirect-normalization style paths rather than runtime failures
- there is still no sampled evidence here of `5xx` server-side instability
- operationally, May 5 `307` volume is not just greater than `404`; it is orders of magnitude larger in the direct request-log pagination view

### C. Sampled May 5 `5xx` status

Checked direct status-filter queries for `5xx` returned no rows.

Judgment:
- sampled May 5 `5xx`: `0`
- current operational focus stays on redirect and missing-path classification

## Practical conclusions

1. The requested Apr 28 through May 5 period is not fully reconstructible from live Vercel Runtime Logs anymore
- the blocker is not a repo-side bug
- the blocker is the current Vercel request-log backend returning `ExceedsBillingLimitError` for the historical windows before May 5

2. The accessible May 5 day window does not show a `5xx` problem
- no sampled `5xx` rows were observed
- the visible non-`200` pattern is primarily `307` plus a smaller `404` tail

3. The accessible May 5 `404` set is mostly scanner noise plus a pricing/stale-path cluster
- repeated pricing misses are the most obvious user-facing cluster in the exact May 5 `404` set
- the WordPress and PHP probes do not suggest product defects by themselves

4. The accessible May 5 `307` sample still points to redirect normalization as the main runtime-log story
- `307` volume is materially higher than `404` in the sampled view
- the top sampled paths are consistent with redirect endpoints or missing-path normalization behavior

## Recommended next actions

1. If exact Apr 28 through May 4 aggregates are still required, export or preserve those windows before the Vercel request-log backend ages them out
- this page cannot reconstruct those dates after the fact from the current backend alone

2. Review the pricing-family misses from the exact May 5 `404` set
- `/pricing`
- `/en-us/pricing`
- `/en/pricing`
- `/our-pricing`
- `/plans-and-pricing`
- `/pricing-plans`

3. Keep separating scanner noise from actionable content/path misses
- ignore WordPress / PHP / env probes for product triage unless they reveal a security issue
- focus on repeated human-looking path families and content-style URLs

4. Continue treating runtime-log analysis here as an operational snapshot, not a source-of-truth traffic metrics system
- the backend currently limits what can be re-queried historically
- future audits should be captured closer to the target dates if exact day-by-day aggregation is needed
