# Korean docs

The Korean translation of the e2e docs. The site serves each page here at
`/docs/ko/<path>`; a page without a translation shows the English page with a
notice. English stays the source of truth.

This translation is best effort. English changes don't wait for it, so a page
here can lag behind its English page until someone who reads Korean updates
it. `pnpm docs:check` warns when a page's outline or code blocks differ from
the English page, or when `navigation.json` is missing a tab or group key or
carries one `docs/docs.json` no longer has. It does not catch changed English
prose or label text.

## Layout

- `docs/ko/<path>.mdx` translates `docs/<path>.mdx`: same path, same file name.
- `navigation.json` holds the Korean labels for every tab and group in
  `docs/docs.json` (`tabs`, `groups`), keyed by the English label. The
  navigation order and pages come from `docs/docs.json`; there is no second
  navigation to keep in sync.
- Images, snippets, and `docs/examples/` are shared with the English pages.

## Updating a translation

1. Translate the text: prose, frontmatter `title`, `description`, and
   `sidebarTitle`, and the human-readable attributes of components (`title`
   on `<Card>`, `<Accordion>`, `<Tab>`, `<Step>`, and the text inside `<Note>`,
   `<Warning>`, `<Tip>`).
2. Keep the outline: the same headings (h1 to h4) at the same levels in the
   same order, the same `<Tab>` and `<Accordion>` elements in the same order,
   and every `id="..."`. The site gives a translated heading the English
   heading's id by position, so links and the language switcher land on the
   same section. `pnpm docs:check` (`scripts/check-docs-translations.ts`) warns
   when the outline drifts.
3. Leave code alone: fenced code blocks (including comments and fence titles),
   inline code, URLs, link targets, and `#anchors` stay exactly as on the
   English page. `pnpm docs:check` warns when a code block differs. Links stay
   docs-root relative (`/quickstart#install`); the site points them at the
   Korean pages.
4. Keep snippet imports relative to the translated file by adding one `..`
   level for `docs/ko/`: `./snippets/x.jsx` becomes `../snippets/x.jsx` at the
   docs root, and `../snippets/x.jsx` becomes `../../snippets/x.jsx` under a
   nested folder such as `docs/ko/ci/`.

When you update a page, bring its outline, code, and labels in line with the
English page, including changes English made since. An English placeholder
heading is fine until someone translates it; deleting the translated page
falls back to English. When an English page moves or is deleted, its
translation moves or goes with it in the same change.

After applying a GitHub review suggestion on wrapped prose, reread the whole
paragraph against the English page. `pnpm docs:check` fails if a line repeats
the end of the line above it, but it cannot detect a silently dropped sentence.

## Style

- Write plain, concise technical Korean that a developer would say out loud.
  Prefer the polite informal style (해요체) in running prose and imperative
  verb endings for instructions («패키지를 설치하세요», «테스트를 실행하세요»).
  Avoid stiff 하십시오체 and literary endings.
- Keep sentences short, as in the English pages. Split a long English
  sentence into two rather than chaining relative clauses.
- Leave a half-width space between Korean and Latin words or inline code:
  `e2e 설정`, `` `test()` 를 호출합니다 ``.
- Keep product, package, and API names in English and Latin script: e2e,
  Playwright, `@e2e-dev/web`, MCP, CI, GitHub Actions. Keep literal CLI
  option labels such as **None** and **Skip for now** unchanged so readers
  can match them in the terminal.
- Never inflect inline code or Latin-script names. When a sentence needs a
  Korean particle, attach it after the Latin term with a space as needed
  («GitHub Actions에서», «`e2e.config.ts` 파일에서»).
- Headings and titles use sentence case for Latin words, like the English
  pages: only the first word and proper names start with a capital letter.
- Do not use en dashes or em dashes. Use a colon, comma, parentheses, or a
  plain hyphen (`-`) instead, and write numeric ranges with words
  («10초에서 16초», «285ms에서 335ms»).
- Use Korean quotation marks («…») in prose when quoting Korean text. Inline
  code and code blocks keep their own quotes.
- Prefer established developer Korean where it is natural (*설정*, *실행*,
  *설치*, *디버깅*, *스크린샷*). Keep framework terms that Korean developers
  leave in English as transliterated loanwords (*에이전트*, *로케이터*,
  *픽스처*, *타깃*, *러너*, *워커*).
- Distinguish *goal* («목표») from *target* («타깃») consistently, since both
  appear on the same pages.
- Translate prose in exported prompt strings (such as `setupPrompt` on
  `quickstart.mdx`), keeping commands, code, and URLs unchanged. Code inside
  fenced blocks stays unchanged, including comments and prompt strings.
- Link to a reference page as «X 레퍼런스» in prose. The closing heading
  «Next» is «다음».

| English | Korean |
| --- | --- |
| app, application | 앱, 애플리케이션 |
| open source | 오픈소스 |
| test, test suite | 테스트, 테스트 스위트 |
| end-to-end test | 엔드투엔드 테스트 (E2E) |
| agent, agentic | 에이전트, 에이전트형 |
| agent step | 에이전트 스텝 |
| agent turn | 에이전트 턴 |
| deterministic | 결정적 |
| engine | 엔진 |
| runner | 러너 |
| fixture | 픽스처 |
| harness | 하네스 |
| locator | 로케이터 |
| matcher | 매처 |
| step | 스텝 |
| assertion, check | 어서션, 확인 |
| statement (text of an assertion) | 진술 |
| target | 타깃 |
| goal | 목표 |
| cache, replay cache | 캐시, 리플레이 캐시 |
| strict cache mode | 엄격 캐시 모드 |
| cache miss | 캐시 미스 |
| hand-off (to the agent) | 에이전트에 넘기기 |
| replay (verb) | 리플레이하다 |
| executor | 실행기 (executor) |
| provider | 프로바이더 |
| hosted browser, hosted device | 호스팅 브라우저, 호스팅 디바이스 |
| device | 디바이스 |
| simulator, emulator | 시뮬레이터, 에뮬레이터 |
| real device | 실기기 |
| lease (a device) | 임대, 임대하다 |
| launch arguments | 실행 인자 |
| permissions | 권한 |
| warm-up | 워밍업 |
| daemon | 데몬 |
| bundle, bundle ID | 번들, 번들 ID |
| test ID | 테스트 ID |
| tap, swipe | 탭, 스와이프 |
| keychain | keychain |
| deep link | 딥 링크 |
| worker | 워커 |
| retry | 재시도 |
| flaky test | 불안정한 테스트 (flaky) |
| attempt | 시도 |
| run (noun) | 실행 |
| trace, trace page | 트레이스, 트레이스 페이지 |
| artifact | 아티팩트 |
| report, reporter | 리포트, 리포터 |
| credentials | 자격 증명 |
| secret | 시크릿 |
| redact | 마스킹하다 |
| session | 세션 |
| judge | 판정 모델 (`judge`) |
| verdict | 판정 |
| decision model | 의사결정 모델 |
| coding agent | 코딩 에이전트 |
| skill, e2e skill | 스킬, e2e 스킬 |
| plugin | 플러그인 |
| prompt | 프롬프트 |
| wizard | 마법사 |
| bug bash | bug bash |
| visual testing | 비주얼 테스트 |
| self-healing tests | 자가 치유 테스트 |
| user flow | 사용자 플로우 |
| flow | 플로우 |
| pull request | 풀 리퀘스트 |
| commit (verb) | 커밋하다 |
| mock | 목, 모킹하다 |
| config, configuration | 설정, 구성 |
| flag (CLI) | 플래그 |
| MCP server | MCP 서버 |
| debugging | 디버깅 |
| screenshot | 스크린샷 |
| snapshot | 스냅샷 |
| semantic tree | 시맨틱 트리 |
| viewport | 뷰포트 |
| headed, headless | headed 모드, headless 모드 |
| hydration | 하이드레이션 |
| origin | origin |
| build, debug build, release build | 빌드, 디버그 빌드, 릴리스 빌드 |
| deploy, deployment | 배포 |
| staging, production | 스테이징, 프로덕션 |
| preview (deployment) | 프리뷰 배포 |
| timeout | 타임아웃 |
| CI job, workflow | CI 잡, 워크플로 |
| shard, sharding | 샤드, 샤딩 |
| required check | 필수 검사 |
| merge queue | 머지 큐 |
| affected tests | 영향받는 테스트 |
| exit code | 종료 코드 |
| subscription | 구독 |
| sign in | 로그인 |
| dev server | 개발 서버 |
| reference (docs) | 레퍼런스 (탭, 카드); X 레퍼런스 (본문) |
| Next (closing heading) | 다음 |
