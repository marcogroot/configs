# Claude Instructions

## PR Comments

- NEVER reply to PR comments on GitHub. Only make the code changes — do not use `gh api` to post replies.

## PR Workflow (CRITICAL - ALWAYS CHECK FIRST)

**BEFORE doing anything else**, check if the user's prompt starts with `NEW PR` or `NEW TASK`.
If it does, you MUST create a branch FIRST before any investigation or coding.

Format: `NEW PR "title"` or `NEW TASK "title"` followed by instructions

**Workflow:**
1. IMMEDIATELY checkout a new branch: `{YOUR_GITHUB_USERNAME}/{title-in-kebab-case}`
2. Implement the requested changes
3. Run `tests` and fix any failures
4. Commit, push, and create PR with the quoted title
5. Keep PR description brief (~3 sentences), no test plan section

Example: `NEW PR "fix slack invite" {update SlackService.java}`
→ Branch: `{YOUR_GITHUB_USERNAME}/fix-slack-invite`
→ PR title: `fix slack invite`

---

## Feature Catalog Codebase

I work mainly on the feature catalog. It has three main code paths:

| Component | Path |
|-----------|------|
| Backend (RPC, services, repositories) | `production/feature_control/app/feature_control_server/src/main/java/team/canva/featurecontrol/server/featurecatalog` |
| Worker (scheduled jobs) | `production/feature_control/app/feature_catalog_server` |
| Frontend (React/admin UI) | `web/src/pages/admin_feature_control` |

**Worker Task Registration**: When adding a new `LeaderTaskRunner` bean in `FeatureCatalogWorkerModule.java`, you MUST also register it in `WorkerLauncher.java` — add the field, retrieve it from the Spring context in the constructor, and call `.start()` / `.stop()` in the respective methods. The bean will not run otherwise.

## After Making Changes

| Change Type | Command to Run |
|-------------|----------------|
| Proto changes | `protos > /dev/null 2>&1` (silent - output suppressed to avoid context overflow) |
| DB schema changes | `jooq` |
| Frontend (TS/TSX) changes | `taz lint "$PATHS_OR_GLOBS"` (pass each file as a separate argument) |
| Any changes (always run) | `tests` |

**Frontend UI Changes — Screenshot Workflow**: After making frontend UI changes, follow these steps when creating the PR. The local dev server (`run-fe`) must be running at `http://127.0.0.1:9090/src/pages/admin_feature_control/#/feature-catalogue`, and the backend (`run-local`) must be running on `localhost:8080`.

**If the dev servers aren't running, start them yourself** — don't skip the screenshot. Run `run-fe` and `run-local` in the background (they take several minutes to start), then monitor their output for readiness signals (`compiled successfully` for `run-fe`, `Started` / port `8080` bound for `run-local`) before navigating. Never abandon the screenshot workflow just because the servers aren't up — bring them up.

1. Take a screenshot of the relevant page. Use a Playwright script to set `localStorage devMode` to `local` (so it reads from the local backend instead of fake data), then navigate:
   ```bash
   node -e "
   const { chromium } = require('/opt/homebrew/lib/node_modules/playwright');
   (async () => {
     const browser = await chromium.launch({ headless: true });
     const page = await browser.newPage();
     page.setDefaultNavigationTimeout(120000);
     page.setDefaultTimeout(120000);
     await page.setViewportSize({ width: 1400, height: 900 });
     await page.goto('http://127.0.0.1:9090/src/pages/admin_feature_control/', { waitUntil: 'commit' });
     await page.evaluate(() => localStorage.setItem('devMode', 'local'));
     await page.goto('about:blank', { waitUntil: 'commit' });
     await page.waitForFunction(
       () => document.getElementById('root') && document.getElementById('root').childElementCount > 0,
       { timeout: 120000 }
     );
     await page.goto('http://127.0.0.1:9090/src/pages/admin_feature_control/#/<path>', { waitUntil: 'commit' });
     await page.waitForFunction(
       () => document.getElementById('root') && document.getElementById('root').childElementCount > 0,
       { timeout: 120000 }
     );
     await page.waitForTimeout(3000);
     await page.screenshot({ path: '/tmp/screenshot_<name>.png', fullPage: true, timeout: 15000 });
     await browser.close();
   })().catch(e => { console.error(e.message); process.exit(1); });
   "
   ```
   **Playwright notes:**
   - Use `/opt/homebrew/lib/node_modules/playwright` — `playwright` is installed globally via Homebrew, not in node_modules
   - Use `waitUntil: 'commit'` (not `'load'` or `'networkidle'`) — the webpack dev server is slow and other strategies time out
   - The webpack dev server takes several minutes for initial JS compilation on a cold start. Wait for `#root` to have children before navigating to the target route
   - The `about:blank` navigation after setting localStorage is needed to force a full SPA reinit

   The `devMode` localStorage key controls the data source: `'local'` = local backend (`run-local`). **Always set `devMode` to `'local'`** — never use `'fake'` unless explicitly told to.
   Note: the page scroll container is `[class*=scrollWrapper]`, not `window`. To screenshot below the fold, scroll that element.
2. Read the screenshot file to visually verify the UI looks correct — check layout, text, spacing, and that nothing is obviously broken
3. If the screenshot doesn't match expectations, fix the code and re-screenshot until correct
4. Upload the screenshot(s) to the PR using the `gh-attach` extension:
   ```bash
   # gh-attach can't parse the SSH remote URL format — temporarily switch to HTTPS first
   git remote set-url origin https://github.com/Canva/canva.git
   gh attach <PR_NUMBER> /tmp/screenshot_<name>.png
   git remote set-url origin org-2562356@github.com:Canva/canva.git
   ```
   This outputs embeddable markdown with blob URLs like `https://github.com/Canva/canva/blob/<sha>/screenshot_<name>.png?raw=true`
5. Update the PR description to include the screenshot markdown (use `gh pr edit <NUMBER> --body "..."`)
6. Cleanup: delete local screenshot files after the PR is created (`rm /tmp/screenshot_<name>.png`)

**Note on `gh release upload`**: The `pr-screenshots` release does not exist in the Canva repo, and the repo's branch protection blocks creating new tags/releases. Use `gh-attach` instead (see step 4).

**RPC Endpoint Changes**: After updating an RPC endpoint, kill and restart the backend (`run-local`), then verify by running `curl` requests against the updated endpoint. You may need to insert dummy data into the local DB first to get a meaningful response.

**Waiting for `run-local` to start**: After launching `run-local` in the background, wait using this pattern — try after 15 s, then 15 s more, then poll. **IMPORTANT: Do NOT start polling immediately — always sleep 15 s first. Most builds finish within 15 s and polling from the start is wasteful and slow.**
```bash
run-local > /tmp/run-local.log 2>&1 &
sleep 15
# try once
if ! curl -s -o /dev/null -w "%{http_code}" "http://localhost:8080/_ajax/catalog/feature?l=1" | grep -q "200"; then
  sleep 15
  # try again, then fall back to polling
  until curl -s -o /dev/null -w "%{http_code}" "http://localhost:8080/_ajax/catalog/feature?l=1" | grep -q "200"; do sleep 5; done
fi
```
Incremental builds (one changed file) finish well within 15 s. Only a cold first build takes longer and will need the poll fallback.

**Common File Locations:**

Base path: `production/feature_control/app/feature_control_server/src/main/java/team/canva/featurecontrol/server/featurecatalog`

| Component | Path |
|-----------|------|
| **Protos** | `protos/src/main/proto/services/feature_control/feature_catalog/` |
| - Main proto | `protos/src/main/proto/services/feature_control/feature_catalog/feature_catalog.proto` |
| - API proto | `protos/src/main/proto/services/feature_control/feature_catalog/feature_catalog_api.proto` |
| **DB Schema** | `production/feature_control/app/feature_control_server/src/main/sql/featurecatalog/create_featurecatalog.sql` |
| **RPC Files** | `{base}/FeatureCatalogServiceRpcRouter.java` |
| **Service Files** | `{base}/*Service.java` (e.g., `FeatureCatalogService.java`, `ReviewService.java`) |
| **Repositories** | `{base}/repository/` |
| **Data Models** | `{base}/model/` |
| **Other domains** | `{base}/llm/`, `{base}/slack/`, `{base}/warehouse/` |

## Local Frontend URL

The frontend dev server (`run-fe`) runs at: `http://127.0.0.1:9090/src/pages/admin_feature_control/#/feature-catalogue`

## Local API Testing

The local RPC server runs on `localhost:8080`. All API endpoints are prefixed with `/_ajax`.

Feature catalog endpoints are under `/_ajax/catalog/`. Examples:
- `curl http://localhost:8080/_ajax/catalog/feature?l=100`
- `curl http://localhost:8080/_ajax/catalog/all-features/ai-summary`

## Running Locally (`run-local`)

The `run-local` shell alias starts the feature control RPC server locally with Snowflake staging connected via JWT auth. It requires `SNOWFLAKE_STAGING_PRIVATE_KEY` (RSA private key, PEM format) in your `.zshrc`.

The username and role default to `feature_catalog__pilot_local` but are overridden to `feature_catalog__pilot_staging` via the alias. The recommended alias:

```bash
alias run-local="script -q /dev/null tools/build/bazel/bazel-exec.sh \
  --target //production/feature_control/app/feature_control_server:rpc-local \
  --env=OPENAI_API_KEY=\$OPENAI_API_KEY \
  --env=SLACK_AUTH_TOKEN=\$SLACK_AUTH_TOKEN \
  --env=JIRA_AUTH_TOKEN=\$JIRA_AUTH_TOKEN \
  --env=CANVA_CLIENT_ID=\$CANVA_CLIENT_ID \
  --env=CANVA_CLIENT_SECRET=\$CANVA_CLIENT_SECRET \
  --env=CANVA_REFRESH_TOKEN=\$CANVA_REFRESH_TOKEN \
  --env=SNOWFLAKE_STAGING_PRIVATE_KEY=\"\$SNOWFLAKE_STAGING_PRIVATE_KEY\" \
  --env=SNOWFLAKE_STAGING_USERNAME=feature_catalog__pilot_staging \
  --env=DW_FEATURECATALOG_IMPL=real"
```

To run without Snowflake entirely (fake warehouse), omit `DW_FEATURECATALOG_IMPL=real`.

## Running Worker Locally (`run-worker`)

The `run-worker` shell alias starts the feature catalog worker. It needs the Snowflake private key for staging access. The recommended alias:

```bash
alias run-worker="script -q /dev/null tools/build/bazel/bazel-exec.sh \
  --target //production/feature_control/app/feature_catalog_server:worker-local \
  --env=WORKER_SERVER_PORT=8081 \
  --env=OPENAI_API_KEY=\$OPENAI_API_KEY \
  --env=SLACK_AUTH_TOKEN=\$SLACK_AUTH_TOKEN \
  --env=JIRA_AUTH_TOKEN=\$JIRA_AUTH_TOKEN \
  --env=SNOWFLAKE_STAGING_PRIVATE_KEY=\"\$SNOWFLAKE_STAGING_PRIVATE_KEY\" \
  --env=SNOWFLAKE_STAGING_USERNAME=feature_catalog__pilot_staging \
  --env=DW_FEATURECATALOG_IMPL=real"
```

The worker's local properties at `production/feature_control/app/feature_catalog_server/src/main/resources/META-INF/worker/featurecatalog.worker.local.properties` must use `privateKey` (not `password`) in the credentials secret for JWT auth to work.

## Testing AI Summaries Locally

AI summaries require both the RPC server (enqueues messages) and the worker (processes them via SQS). The worker needs real Snowflake staging for warehouse context and a valid `OPENAI_API_KEY` for LLM calls.

### Prerequisites
- Docker running (`restart-docker`) — needed for MySQL, ZooKeeper, Localstack (SQS)
- `run-local` and `run-worker` both running with `DW_FEATURECATALOG_IMPL=real`

### Triggering summaries via SQS

The RPC POST endpoints enqueue messages to `feature_catalog_ai_summary_queue` in Localstack SQS. The worker's `AiSummaryMessageHandler` consumes them. You can also send messages directly to the queue:

```bash
# Feature Group summary (entityType "D" = FEATURE_GROUP)
AWS_ACCESS_KEY_ID=test AWS_SECRET_ACCESS_KEY=test aws --endpoint-url http://localhost:4566 sqs send-message \
  --queue-url "http://sqs.us-east-1.localhost.localstack.cloud:4566/000000000000/feature_catalog_ai_summary_queue" \
  --message-body '{"entityId":"<GROUP_ID>","entityType":"D","attemptNumber":0,"newPrompt":false,"filterHash":0,"planTypes":[],"planStatuses":[],"platforms":[],"regions":[],"messageType":"FEATURE_GROUP"}' \
  --region us-east-1

# Feature Group Compare (entityType "E" = FEATURE_GROUP_COMPARE)
AWS_ACCESS_KEY_ID=test AWS_SECRET_ACCESS_KEY=test aws --endpoint-url http://localhost:4566 sqs send-message \
  --queue-url "http://sqs.us-east-1.localhost.localstack.cloud:4566/000000000000/feature_catalog_ai_summary_queue" \
  --message-body '{"entityId":"<ID1>,<ID2>","entityType":"E","attemptNumber":0,"newPrompt":false,"filterHash":0,"planTypes":[],"planStatuses":[],"platforms":[],"regions":[],"messageType":"FEATURE_GROUP_COMPARE","featureGroupIds":["<ID1>","<ID2>"]}' \
  --region us-east-1

# All Features summary
AWS_ACCESS_KEY_ID=test AWS_SECRET_ACCESS_KEY=test aws --endpoint-url http://localhost:4566 sqs send-message \
  --queue-url "http://sqs.us-east-1.localhost.localstack.cloud:4566/000000000000/feature_catalog_ai_summary_queue" \
  --message-body '{"filterHash":0,"planTypes":[],"planStatuses":[],"platforms":[],"regions":[],"messageType":"ALL_FEATURES"}' \
  --region us-east-1
```

**Enum wire values** (Jackson `@JsonValue` on protobuf enums): `entityType` uses `"A"` = FEATURE, `"B"` = FEATURE_ACTION, `"C"` = ALL_FEATURES, `"D"` = FEATURE_GROUP, `"E"` = FEATURE_GROUP_COMPARE. `messageType` uses Java enum names (`ENTITY`, `ALL_FEATURES`, `FEATURE_GROUP`, `FEATURE_GROUP_COMPARE`).

### Checking results

```bash
# Check if summary was persisted
docker exec feature_control_server-feature-catalog-mysql-1 mysql -u root featurecatalog \
  -e "SELECT entity_id, entity_type, LEFT(summary, 200) FROM ai_summary ORDER BY _id DESC LIMIT 5;"

# Delete existing summary to force regeneration
docker exec feature_control_server-feature-catalog-mysql-1 mysql -u root featurecatalog \
  -e "DELETE FROM ai_summary WHERE entity_id = '<ENTITY_ID>';"

# Check queue state
AWS_ACCESS_KEY_ID=test AWS_SECRET_ACCESS_KEY=test aws --endpoint-url http://localhost:4566 sqs get-queue-attributes \
  --queue-url "http://sqs.us-east-1.localhost.localstack.cloud:4566/000000000000/feature_catalog_ai_summary_queue" \
  --attribute-names ApproximateNumberOfMessages ApproximateNumberOfMessagesNotVisible --region us-east-1

# Purge stuck messages
AWS_ACCESS_KEY_ID=test AWS_SECRET_ACCESS_KEY=test aws --endpoint-url http://localhost:4566 sqs purge-queue \
  --queue-url "http://sqs.us-east-1.localhost.localstack.cloud:4566/000000000000/feature_catalog_ai_summary_queue" \
  --region us-east-1
```

### Troubleshooting
- **No summary generated**: Check worker logs for errors. The worker needs feature groups and features in the local MySQL DB. Use `SELECT * FROM feature_group_entity;` and `SELECT * FROM feature_feature_group;` to verify.
- **"Data too long for entity_id"**: The `ai_summary.entity_id` column must be `VARCHAR(255)` (not `CHAR(11)`) to support comma-separated compare IDs. Run the ALTER if needed: `ALTER TABLE ai_summary MODIFY COLUMN entity_id VARCHAR(255) CHARACTER SET ascii COLLATE ascii_bin NOT NULL;`
- **Snowflake query returns empty**: The feature IDs in local DB must exist in Snowflake staging data. Not all local test features have warehouse data.

## Docker/OrbStack Debugging

### System Overview
- Uses **OrbStack** (lightweight Docker Desktop alternative for macOS)
- Aliases: `restart-docker`, `stop-docker`, `stop-docker-h`
- Containers run MySQL (3306, 3307, 3308), Zookeeper (2181), Localstack (4566)

### Local Database Details

| Database | Container | Port | DB Name | Username | Password |
|----------|-----------|------|---------|----------|----------|
| Feature Control | `feature_control_server-mysql-1` | 3306 | `featurecontrol` | root | (empty) |
| Feature Catalog | `feature_control_server-feature-catalog-mysql-1` | 3307 | `featurecatalog` | root | (empty) |
| Major Launch | `feature_control_server-major-launch-mysql-1` | 3308 | `majorlaunch` | root | (empty) |

Connect to a local DB: `docker exec <container> mysql -u root <db_name> -e "<SQL>"`

Example: `docker exec feature_control_server-feature-catalog-mysql-1 mysql -u root featurecatalog -e "SHOW TABLES;"`

Schema files: `production/feature_control/app/feature_control_server/src/main/sql/`
Init data files: `production/feature_control/app/feature_control_server/src/main/sql/featurecatalog/init_featurecatalog_*.sql`

When adding a new table, update both `create_featurecatalog.sql` (schema) and optionally create an `init_featurecatalog_<table>.sql` (seed data) + reference it in `init_featurecatalog_all.sql`.

### Common Issues & Fixes

**Issue: `restart-docker` fails with "port already in use" errors**

Debug steps:
```bash
# 1. Check if OrbStack daemon is running
docker ps

# 2. Check for stale containers
docker ps -a

# 3. Check for stale networks
docker network ls

# 4. Force cleanup (if restart-docker fails)
docker compose -f production/feature_control/app/feature_control_server/docker-compose.yml down -v --remove-orphans
docker system prune -f

# 5. Check for port conflicts
lsof -i :3306 -i :3307 -i :3308 -i :2181 -i :4566

# 6. Restart OrbStack if needed
# Option 1: Via CLI
orbstack restart

# Option 2: Via GUI
# Quit OrbStack from menu bar and reopen

# 7. Start fresh
restart-docker
```

**Issue: Port already in use**
```bash
# Find process using port
lsof -i :3306

# Kill specific process
kill -9 <PID>
```

**Issue: Containers won't stop**
```bash
# Force stop the compose stack first
stop-docker

# If that doesn't work, force remove all containers
docker rm -f $(docker ps -aq)
```

## Canva Connect OAuth (PKCE Flow)

When testing Canva Connect API locally, use PKCE flow to get an access token.

**Run the OAuth helper script:**
```bash
python3 production/feature_control/scripts/canva_oauth.py
```

This generates:
1. A code verifier (saved to `/tmp/code_verifier.txt`)
2. The authorization URL to open in your browser
3. The curl command to exchange the code for tokens

**After authorizing**, exchange the code:
```bash
curl -X POST "https://api.canva.com/rest/v1/oauth/token" \
  -u "$CANVA_CLIENT_ID:$CANVA_CLIENT_SECRET" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "grant_type=authorization_code&code={AUTH_CODE}&code_verifier=$(cat /tmp/code_verifier.txt)"
```

**Important notes:**
- Refresh tokens are **single-use** - each refresh rotates the token
- Save the new `refresh_token` from each response to your `.zshrc`

## Canva Connect Assets

Uploaded assets for use in brand template autofill:

| Name | Asset ID | Description |
|------|----------|-------------|
| My Avatar | `MAG-jLUd2O0` | Profile picture for pm_image field |

**Brand Template ID:** `EAG-iF11-XI` (TEST BT Accessibility Captions)

## Code Style

- Do not add comments to the code
- Do not create interfaces unless there are multiple implementations
- **Service method naming**: Name service methods specifically to avoid ambiguity. If a method operates on a specific entity type (e.g., features vs feature groups), include that in the name (e.g., `getTopFeatureLoops` not `getTopLoops`)
- **Fake services**: When adding a method to a service interface, always add the corresponding implementation to the fake service too
- **Unused imports**: After refactoring, verify no unused imports remain — they will fail lint
- **Imports**: Always import classes directly rather than using fully qualified class names inline (e.g., `import com.fasterxml.jackson.databind.ObjectMapper;` then use `ObjectMapper`, not `com.fasterxml.jackson.databind.ObjectMapper`)

## TypeScript Rules (CRITICAL)

- Never cast as `any` - this is forbidden unless EXPLICITLY allowed
- Never use the `!` operator with TypeScript
- TypeScript errors are NOT ok - you cannot leave the state with type errors
- For the default case of a switch statement which will never be reached but is still required, throw `new UnreachableError(exhaustiveType)` from `import { UnreachableError } from 'base/preconditions';`
- **Explicit return types required** (`--isolatedDeclarations`): All exported functions/components and all MobX `@computed` getters MUST have explicit return type annotations. `taz lint` does NOT catch these — they are only caught by the remote build. Always add return types to avoid remote-only failures:
  - Exported React components: `): JSX.Element =>`
  - `@computed` getters: `get foo(): SomeType {`

## TypeScript Class Conventions

- **Default accessibility**: Class members are public by default - don't declare `public` explicitly
- **Only declare modifier when private**: Only use `private` when the member is actually private

## Generated Files

- The `tsconfig.json` and `BUILD.bazel` files are auto-generated by the `taz g` command - NEVER manipulate these by hand
- Only use `taz` to regenerate them

## Strings & Messages

- Strings must live in `*.messages.ts` files with a `@dontTranslate` comment (translation isn't necessary in this app)

Example:
```ts
export const FeatureManagementMessages = {
  /** @dontTranslate */
  copyToClipboard: () => 'Copy to clipboard',
};
```

## Easel Layout Components (prefer over custom CSS)

Always use Easel layout components instead of writing custom CSS for layout. Custom CSS for layout will be rejected in PR review.

| Need | Easel Component | Import |
|------|----------------|--------|
| Vertical stack with spacing | `<Rows spacing="2u">` | `ui/base/layout/layout` |
| Equal-width grid | `<Grid columns={2} spacing="2u">` | `ui/base/layout/layout` |
| Horizontal row, items apart | `<Columns spacing="0" align="spaceBetween">` | `ui/base/layout/layout` |
| Fluid column | `<Column>` | `ui/base/layout/layout` |
| Content-width column | `<Column width="content">` | `ui/base/layout/layout` |

**Tooltip descriptions are plain strings only** — `tooltipDescription` on Button accepts `string`, not `React.ReactNode` or `SafeHtml`. Links cannot appear inside tooltips.

## CSS

- CSS is only ever used as CSS modules by importing from the CSS file

Example:
```css
/* thing.css */
.containerHidden {
    overflow: hidden;
}
```

```ts
// thing.ts
import styles from './thing.css';

<div className={styles.containerHidden} />
```

## Dark Mode / Theming

- Use the `useThemedMedia` hook from `ui/base/theme/escape_hatch` to switch between light/dark assets (e.g., logos, icons)
- Do NOT render both light and dark variants and toggle visibility with CSS — use `useThemedMedia` to select the correct asset at runtime

Example:
```tsx
import { useThemedMedia } from 'ui/base/theme/escape_hatch';

const themedMedia = useThemedMedia({
  logo: { light: lightLogoUrl, dark: darkLogoUrl },
});

return <img src={themedMedia?.logo ?? lightLogoUrl} alt="" />;
```

## React & MobX Architecture Patterns

- **Presenters**: Business logic, depend on Stores, use `@action.bound` for handlers. NO observable state!
- **Stores**: Own state with `@observable`/`@observable.ref`, `@computed` for derived values, **NO ACTIONS**
- **Store scoping**: Each domain/feature should have its own store. Do NOT add domain-specific state to shared/parent stores (e.g., don't put "top loops" state in a general `FeatureDetailsStore` — create a dedicated `TopLoopsStore` instead)
- **Dumb React components**: Pure view functions - NEVER receive MobX types, Presenters, or Stores as props
- **Create files**: Run outside React, instantiate dependencies, return `observer(() => JSX)` components
- **Named exports only**: No default exports
- **🚨 CRITICAL**: Never pass stores or presenters directly into React components as props
- Components can only accept normal objects, strings, arrays, etc. - NO MobX types, Presenters, or Stores
- Resolve MobX values in observer components before passing to dumb components
- Never use React context
- Never use MobX `reaction` - you can use `autorun` sparingly but check with me first

## Import Order

Imports must be **alphabetically ordered within each group** (enforced by `@canva/ts/import-source-order` eslint rule). Run `taz check` to auto-fix.

Example — imports from `ui/base/*` must be sorted alphabetically:
```ts
import { HtmlMessage } from 'ui/base/html_message/html_message'; // H before I
import { InfoIcon } from 'ui/base/icons/info/icon';
```

## Lint and Tests

- Linting: run `taz check --fix` - takes a while, so only do it if necessary (usually at the end after development)
- Frontend tests must run from the `web/` directory: `cd {YOUR_WEB_DIR} && pnpm test {directory}`
- When asked to finish, run from the `web/` directory: `cd {YOUR_WEB_DIR} && pnpm fin --compact --reduceAnimations`
- This is the ONLY way to lint TypeScript - DO NOT ever use `tsc` directly!
- Integration tests: `cd {YOUR_WEB_DIR} && USER_LOCALE=en pnpm test:func:ts src/pages/admin_feature_control/feature_catalog/ --browser safari`

## Testing Patterns

- Use `setup()` pattern
- Test create components, not dumb components
- Use `userEvent` for interactions
- Use `createMockInstance()` for mocks
- NEVER use `jest.mock`
- Don't stub out components in tests
- Don't use test IDs inside unit tests
- Don't await `userEvent` actions (we're using userEvent 13)
- Import `'@testing-library/jest-dom'` and `{ render, screen } from 'ui/base/testing/testing'` for component tests
- Use `screen.getByRole('button', ...)` when trying to click an option
- Import associated messages files instead of hardcoding strings in tests
- For checking disabled state: `expect(element.getAttribute('aria-disabled')).toBe('true')`

## Component Library

- Located at `src/ui/base` - often have `AGENT.md` files with documentation

## Git

- NEVER commit to master or green branches
- CRITICAL: Never commit `bootstraps.ts` or `config_flag.ts` unless explicitly instructed
- Always prefer merge over rebase unless specifically asked to rebase

## Feature Gating Pattern

When creating pages that should only be visible to certain users (e.g., admin-only pages), use `<NotFound />` instead of redirects:

```tsx
// GOOD: Return NotFound for unauthorized users
if (!enableAdminControls) {
  return <NotFound />;
}

// BAD: Don't use useEffect with redirect
useEffect(() => {
  if (!enableAdminControls) {
    navigate.toPath(somePath, true);
  }
}, []);
```

This pattern is simpler and avoids unnecessary navigation effects.

## React Component Architecture

When writing React components, follow this separation of concerns:

**Presentational Components** (e.g., `action_bar.tsx`, `button.tsx`, UI components):
- Should NOT contain business logic
- Should receive callbacks as props (e.g., `onFavourite`, `onClick`)
- Should receive computed state as props (e.g., `isFavourited`, `isSelected`)
- Use the truthiness of optional callback props to conditionally render features
- Render JSX directly inline - avoid helper functions like `renderButton()` unless there's complex conditional logic

**Container Components** (e.g., `create.tsx`, page containers):
- Should contain all business logic
- Should handle state management and side effects
- Should pass callbacks and computed state to presentational components
- Should call services, presenters, and stores directly

**Example:**
```tsx
// Presentational component - action_bar.tsx
export const ActionBar = ({ onSave, isSaved }: { onSave?: () => void; isSaved: boolean }) => (
  <div>
    {onSave && <Button onClick={onSave)}>{isSaved ? 'Unsave' : 'Save'}</Button>}
  </div>
);

// Container component - create.tsx
const Container = observer(() => {
  const isSaved = feature.savedAt != null;

  const handleSave = async () => {
    await presenter.toggleSave(feature.id);
  };

  return <ActionBar onSave={featureFlag() ? handleSave : undefined} isSaved={isSaved} />;
});
```
