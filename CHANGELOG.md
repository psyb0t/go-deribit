# Changelog

All notable changes per release. Versions follow [semver](https://semver.org).

## v0.7.0, 2026-12-29

- Breaking: removed `PublicGetLastSettlementsByCurrency` and `PublicGetLastSettlementsByInstrument` from `Client`, `ClientInterface`, `ClientWithResponses` and `ClientWithResponsesInterface`, with their `WithResponse` variants, request builders, `Parse...Response` functions, and the `Params` and `Response` types. Use the private settlement history methods instead.
- Breaking: removed `PublicSettlement`, `PublicSettlementResponse`, `PublicSettlementResponseJsonrpc` and `PublicSettlementResponseJsonrpcN20`.
- Added `PrivateGetBlockRfqAccountQuoteLimits` and `PrivateSetBlockRfqAccountQuoteLimits` to `Client` and `ClientInterface`, and the `WithResponse` methods to `ClientWithResponses`, with the `BlockRfqAccountQuoteLimit` type and the matching params, request and response types.
- Breaking: removed the enum types `PublicGetOrderBookParamsDepth` and `PublicGetOrderBookByInstrumentIdParamsDepth` with their constants and `Valid` methods.
- Breaking: the `Resolution` field of `PublicGetTradingviewChartDataParams`, the `Currency` field of `PrivateGetAddressBookParams`, `PrivateRemoveFromAddressBookParams` and `PrivateUpdateInAddressBookParams`, and the `Id` field of `PrivateCancelWithdrawalParams` are now union types. The params structs are no longer comparable. `PublicGetTradingviewChartDataParamsResolution` is removed in favor of `PublicGetTradingviewChartDataParamsResolution0` and `PublicGetTradingviewChartDataParamsResolution1`.
- Breaking: `Deposit` and `Withdrawal` no longer have their fields directly and are no longer comparable. `PrivateGetDepositsResponse_Result_Data_Item` and `PrivateGetWithdrawalsResponse_Result_Data_Item` are new union types with `AsDeposit` and `AsWithdrawal` methods.
- Breaking: removed `CustodyNameCobo` and the fields `WithdrawalAddress`, `WithdrawalAddressChange` and `PendingWithdrawalAddres` of `CustodyAccount`.
- Breaking: changed `PublicGetInstrumentsParams.Currency` to `*CurrencyWithAny`, `PrivateDepositAddressResponse.Result` to a pointer, and `PublicListApiKeysResponse.Result` from `[]ApiKey` to `[]ListedApiKey`.
- Breaking: `EstimatedDeliveryPrice` and `OpenInterest` in `TickerNotification`, and `OpenInterest` in `TickerNotificationWithBidsAndAsks`, are now pointers. The same fields in the `ws` ticker payload changed from `float64` to `*float64`.
- Added `OptionKind` to `PublicGetLastTradesByCurrencyParams` and `PublicGetLastTradesByCurrencyAndTimeParams`, and `ChangeId` and `EstimatedDeliveryPrice` to `TickerNotificationWithBidsAndAsks`.
- Breaking in `ws`: `TickSizeSteps` in `InstrumentCreationKindCurrencySubscriptionMessagePayloadParamsData` is now a slice of `InstrumentCreationKindCurrencySubscriptionMessagePayloadParamsDataTickSizeStepsItem`, and the old `...TickSizeSteps` type is removed.
- Fixed `scripts/patch-spec.sh` to wrap `tick_size_steps` in an array only when the spec still declares a single object. `Instrument.TickSizeSteps` stays `*[]TickSizeStep`.

## v0.6.0, 2026-12-22

- Breaking: removed the type `Settlement`. Use `UserSettlement` for private settlement history and `PublicSettlement` for public settlement results.
- Breaking: changed `Settlements` in the `Result` of `PrivateSettlementResponse` from `[]Settlement` to `[]UserSettlement`. Callers that declare or pass `[]Settlement` must switch to `[]UserSettlement`.
- Changed `Settlements` in the `Result` of `PublicSettlementResponse` to `[]PublicSettlement`. It has the same fields as the old `Settlement`.
- Added `UserSettlement`. `Funding` is now optional (`*float64`), because it is present only on `settlement` records of perpetual instruments. `Type` is now `SettlementEventType` instead of `SettlementType`.
- Added `SettlementEventType` with the constants `SettlementEventTypeSettlement`, `SettlementEventTypeDelivery`, `SettlementEventTypeExercise` and `SettlementEventTypeBankruptcy`, and a `Valid` method. `exercise` covers options on futures that deliver into a position in the underlying future.
- Updated doc comments on the settlement types. `ProfitLoss` and `SessionProfitLoss` in `PublicSettlement` are platform-wide aggregates for the event, not per-account values.

## v0.5.1, 2026-12-18

- Documentation only. Doc comments on `Trades` in the `Result` of `PrivateBuyAndSellResponse` and `PrivateEditResponse` now say that spot orders routed to Coinbase Exchange report fills asynchronously. `trades` can be empty in the first response even if the order has filled, so callers should subscribe to `user.trades.{instrument_name}.{interval}`.
- The doc comment on `Delta` in `Position` and `PositionWithOpenOrdersMargin` now says the value is in the instrument's base currency, for inverse and linear instruments.
- No exported identifiers changed.

## v0.5.0, 2026-12-15

- Removed the types `QuoteAsksExecutionInstruction`, `QuoteAsksExecutionInstructionAllOrNone`, `QuoteAsksExecutionInstructionAnyPartOf`, `QuoteBidsExecutionInstruction`, `QuoteBidsExecutionInstructionAllOrNone` and `QuoteBidsExecutionInstructionAnyPartOf`. Use `BlockRfqQuoteLevelExecutionInstruction` and its `AllOrNone` and `AnyPartOf` constants instead.
- Changed `QuoteAsks` and `QuoteBids` from slices of anonymous structs to `[]BlockRfqQuoteLevel`. Code that built or declared the old anonymous struct type must use `BlockRfqQuoteLevel`. The `ExecutionInstruction` field is now `*BlockRfqQuoteLevelExecutionInstruction`.
- Added `BlockRfqQuoteLevel` and `BlockRfqQuoteLevelExecutionInstruction`, with a `Valid` method on the enum.
- Updated the doc comments of `BlockRfq.Asks` and `BlockRfq.Bids`, and the `Asks` and `Bids` fields in `ws`. They are aggregated price levels: each `all_or_none` quote is its own level, and `any_part_of` quotes merge into at most one multi-maker level that appears once their total reaches the Block RFQ amount. After the Block RFQ closes, only the top level is kept.
- Reworded the `Price`, `Amount` and `ExpiresAt` comments on the `ws` block RFQ taker `AsksItem` and `BidsItem` types to describe levels instead of single quotes.

## v0.4.5, 2026-12-11

- Raised the `go` directive in `go.mod` to 1.26.12. Builds with an older toolchain now need to upgrade. The release fixes three `net/http` vulnerabilities in the Go standard library that `govulncheck` reported: GO-2026-7052, GO-2026-7051 and GO-2026-7049.
- Moved the development image in `Dockerfile.dev` to `golang:1.26.12-trixie` and updated the Go version note in the setup reference. The exported API is unchanged.

## v0.4.4, 2026-12-07

- Updated the doc comments of `UserChangesInstrumentNameIntervalAddressTemplate` and `UserChangesKindCurrencyIntervalAddressTemplate` in `ws`. The `user.changes` channels send notifications that can include `trades`, `orders` and `positions` arrays. The `positions` array carries the updated position for each affected instrument, so callers can skip polling `private/get_positions`.

## v0.4.3, 2026-12-04

- Added a "Temporarily disabled" note to the doc comments of `PublicGetLastSettlementsByCurrency` and `PublicGetLastSettlementsByInstrument`, on `Client`, `ClientInterface`, `ClientWithResponses` and `ClientWithResponsesInterface`. Deribit switched both methods off for all connections. REST and WebSocket requests fail with `method_switched_off_by_admin` (code 13025). The note points to `private/get_settlement_history_by_instrument` and `private/get_settlement_history_by_currency` instead.

## v0.4.2, 2026-12-01

- Added a rate limit note to the doc comments of `PublicGetOrderBook`, `PublicGetOrderBookByInstrumentId` and the `public/ticker` method, on `Client`, `ClientInterface`, `ClientWithResponses` and `ClientWithResponsesInterface`. The three endpoints share one limit of 1 request per second with a burst of 5, counted per sub-account when authenticated and per IP address otherwise. Requests over the limit fail with `too_many_requests` (code 10028).

## v0.4.1, 2026-11-30

- Added a note to the ticker subscription docs in `ws`: the 1 millisecond `raw` interval describes event aggregation, ticker updates are sent at most once every 100 ms, and best bid, best ask or instrument state changes are still sent immediately.

## v0.4.0, 2026-11-20

- Added `Currencies` (`*[]string`) to `PrivateGetAccountSummariesParams` to request summaries for chosen currencies only.
- Changed the type of `Currency` in `PrivateGetSubaccountsDetailsParams` from `Currency` to `WalletCurrency`. Callers that set it must pass the new type.
- Changed the anonymous `Result` struct types of `PrivateAccountResponse` and `PrivateAccountSummariesResponse`. They gained fields such as `AvailableSubaccountTransferFunds`, `DepositAddress` and `HasNonBlockChainEquity`, and the new enum-typed fields for fee type, margin model, self-trading reject mode and user origin. `PrivateAccountSummariesResponse` is no longer comparable with `==`. Code that names these result structs in full must change.
- Changed the `Result` item types of `PrivateGetSubaccountsResponse` and `PrivateGetSubaccountsDetailsResponse`. The open orders in the details result are now an inline struct instead of `[]Order`, so callers that assign them to `Order` must change.
- Added the enum types `PrivateAccountResponseResultFeesDefaultType`, `PrivateAccountResponseResultMarginModel`, `PrivateAccountResponseResultSelfTradingRejectMode` and `PrivateAccountResponseResultUserOrigin`, with their constants and `Valid` methods. Matching types and constants exist for `PrivateAccountSummariesResponse` (`PrivateAccountSummariesResponseResultSelfTradingRejectMode`, `PrivateAccountSummariesResponseResultSummariesFeesDefaultType`, `PrivateAccountSummariesResponseResultSummariesMarginModel`, `PrivateAccountSummariesResponseResultUserOrigin`).
- Rewrote doc comments for the account, account summaries, subaccounts, subaccount details, remove subaccount and change subaccount name methods to match the updated Deribit specs.

## v0.3.0, 2026-11-17

- Added `PrivateGetCtnId` to `ClientInterface` and `Client`, and `PrivateGetCtnIdWithResponse` to `ClientWithResponsesInterface` and `ClientWithResponses`, for the new private CTN id endpoint.
- Added the supporting types `PrivateGetCtnIdResponse`, `PrivateGetCtnIdResponse2`, `PrivateGetCtnIdResponseJsonrpc` and the constant `PrivateGetCtnIdResponseJsonrpcN20`, plus `NewPrivateGetCtnIdRequest` and `ParsePrivateGetCtnIdResponse2`.
- Changed the type of `SelfTradingExtendedToSubaccounts` in the results of `PrivateAccountResponse` and `PrivateAccountSummariesResponse` from `*string` to `*bool`. Callers that read this field must update their code.
- Updated the `open_interest` note in the ticker subscription docs in `ws` to say it is always reported with an 8-hour delay.

## v0.2.3, 2026-11-14

- Documentation only. Doc comments in the REST client and in `ws/` now write "Block Trade" with capitals, as the Deribit specs do.
- The comments on `BlockTradeId`, `BlockTradeIdInResult` and `BlockTradeLegCount`, and on the `Id` and `AppName` fields of trade items, now say the value can belong to a Block RFQ trade as well.
- The comment on `EnabledFeatures` and `ApiKeyFeatures` fixes the `restricted_block_trades` description ("block_trade read scope").
- No exported identifiers changed.

## v0.2.2, 2026-11-11

- Added `BlockDelayed` to `PublicTrade`, `UserTrade` and the trade items of the `trades`, `user.trades`, `user.combo_trades` and `user.changes` channels in `ws/`.
- Added `VolumeRealtime`, `VolumeRealtimeNotional`, `VolumeRealtimeUsd`, `VolumeDelayed`, `VolumeDelayedNotional` and `VolumeDelayedUsd` to `BookSummary` and `Stats`, and to the stats in the `ticker` and `incremental_ticker` channels in `ws/`.
- Added `SelfTradingExtendedAcrossMembers` (`*bool`) to the results of `PrivateAccountResponse` and `PrivateAccountSummariesResponse`. Code that names those anonymous result struct types in full needs the new field.
- Raised the required Go version from 1.26.10 to 1.26.11 in `go.mod` and the development image, which fixes the `net/http` vulnerability GO-2026-6859 found by govulncheck.

## v0.2.1, 2026-10-31

- Documentation only. The doc comment on `ChartVolume` in the REST client now reads "Traded volume within a single candle" instead of "todo".
- The doc comments on the 43 subscription request methods in `ws/` link to docs.deribit.com/articles/notifications instead of the old deribit.mintlify.app address.
- No exported identifiers changed.

## v0.2.0, 2026-10-29

- Regenerated from Deribit's current OpenAPI and AsyncAPI specs. The AsyncAPI rewrite broke `scripts/patch-asyncapi.sh`, so scheduled regeneration had stopped.
- Breaking, REST: 122 model types lose the numeric suffix oapi-codegen added to avoid name collisions, for example `PrivateBuyAndSellResponse2` is now `PrivateBuyAndSellResponse`. `ErrorResponse`, `DepositResponse`, `CurrencyPortfolioCurrency`, `GetlistCustodyAccounts200responseResponse` and `Getunsubscribe200responseResponse` are removed. The 186 operations are unchanged.
- Breaking, WebSocket: the `user.changes` channels no longer have the singular `Position` field, only `Positions`. Nested arrays that were element types are now typed slices with `Item` types, such as the trades in the `block_rfq` channels and `trade_allocations`. Order `price` is a union type, and the quote `best_bid_amount` and `best_ask_amount` fields are pointers. The block trade confirmation `state` and `counterparty_state` fields, the `instrument.creation` payload and the `user.lsp` configuration are typed.
- `scripts/patch-asyncapi.sh` makes `settlement_price` optional and adds `max_show` on the `positions` and `orders` arrays the spec now defines, instead of building `positions` from the singular `position` schema.

## v0.1.4, 2026-10-28

- Updated Semgrep in the development image to 1.182.1 and refreshed its locked dependencies. certifi 2026.10.23 drops the emSign root CAs whose intermediate keys were compromised (GHSA-6q48-6c7w-9gw2).
- Dependabot no longer opens pull requests for `mcp` or the OpenTelemetry packages in `requirements-semgrep.txt`. Semgrep pins their versions itself, so bumping one of them on its own cannot install.
- Updated kin-openapi, which the code generator uses, from 0.142.0 to 0.149.0. The newer version fixes several panics on malformed specs reported in GitHub security advisories.
- The security scan merges its two gitleaks runs into one SARIF run. GitHub code scanning rejects a report with two runs from the same tool, so no scan results had been uploaded.

## v0.1.3, 2026-10-27

- The development image is based on Debian (`golang:1.26.10-trixie`) instead of Alpine. Alpine keeps only the latest build of each package, so the exact pins broke the image build whenever a package was updated. System packages now come from the snapshot.debian.org date the base image was built from, which keeps them fixed for a given base image digest. jq 1.8.2, shellcheck 0.11.0 and shfmt 3.13.1 keep their versions, and Semgrep runs in its own virtual environment.
- Raised the minimum Go version in `go.mod` from 1.26.9 to 1.26.10, which fixes the `crypto/x509` vulnerability GO-2026-6809 found by govulncheck.
- The issue-pull workflow runs at hours derived from the repository name instead of the same four hours as every other repository.

## v0.1.2, 2026-10-17

- `make sec` no longer fails on the generated client's free-form JSON fields. Semgrep's unsafe-deserialization-interface rule is skipped for `client.gen.go` only. It still runs on handwritten code and the WebSocket package, and every other rule still runs on the generated client.
- The v0.1.1 documentation update (the `go doc` lookup section, the license field and the OpenClaw `requires` fix in the agent skill) reaches ClawHub with this release, because the v0.1.1 pipeline stopped at that check.

## v0.1.1, 2026-10-17

- Documentation only. The agent skill explains how to look up every endpoint, parameter and model with `go doc` or on pkg.go.dev, and declares its license.
- The README points to the full API reference, and the examples in the README and the skill were checked against the current code.
- `AGENTS.md` says the AsyncAPI patch makes `app_name` optional on block trade confirmations, as the generated code does.

## v0.1.0, 2026-10-17

- Added `deribit`, a REST client generated with oapi-codegen from [Deribit API version 2.1.1, OpenAPI 3.0.0](https://docs.deribit.com/specifications/deribit_openapi.json). It covers all 186 paths: market data, instruments, accounts, positions, orders, transfers and account administration.
- Added `deribitws` in `ws/`, generated with gen-asyncapi from [Deribit Subscriptions version 1.0.0, AsyncAPI 3.0.0](https://docs.deribit.com/specifications/deribit_asyncapi.json), covering all 43 subscription channels.
- Number fields use `float64`. `make generate` downloads both specs, applies the documented patches and regenerates the clients. The specs are not committed.
- Added the `go-deribit` agent skill with setup and usage references.
