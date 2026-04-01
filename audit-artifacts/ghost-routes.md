# Ghost Route Scan

- Generated at: 2026-03-31T10:38:06.985Z
- Total routes: 269
- Scope: explicit server-side route definitions in Ghost core web layer

## Notes

- Includes explicit API-style routes from admin/content/members/comments/webmentions/well-known/testmode.
- Excludes dynamic frontend content routes generated from theme/router configuration.
- Excludes static asset wildcard handlers.

## Routes

| Method | Path | Group | Source | Handler Summary |
|---|---|---|---|---|
| GET | /ghost/.well-known/jwks.json | well_known | ghost/core/core/server/web/well-known.js:21 | `cache, async function jwksMiddleware(req, res) { const jwks = await getSafePublicJWKS(` |
| GET | /ghost/api/400 | testmode | ghost/core/core/server/web/api/testmode/routes.js:11 | `(req, res) => res.sendStatus(400)` |
| GET | /ghost/api/404 | testmode | ghost/core/core/server/web/api/testmode/routes.js:12 | `(req, res) => res.sendStatus(404)` |
| GET | /ghost/api/500 | testmode | ghost/core/core/server/web/api/testmode/routes.js:10 | `(req, res) => res.sendStatus(500)` |
| GET | /ghost/api/admin/actions | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:348 | `mw.authAdminApi, http(api.actions.browse)` |
| POST | /ghost/api/admin/authentication/global_password_reset | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:293 | `mw.authAdminApi, http(api.authentication.resetAllPasswords)` |
| GET | /ghost/api/admin/authentication/invitation | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:289 | `http(api.authentication.isInvitation)` |
| POST | /ghost/api/admin/authentication/invitation | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:288 | `http(api.authentication.acceptInvitation)` |
| POST | /ghost/api/admin/authentication/password_reset | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:282 | `shared.middleware.brute.globalReset, shared.middleware.brute.userReset, http(api.authentication.generateResetToken)` |
| PUT | /ghost/api/admin/authentication/password_reset | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:287 | `shared.middleware.brute.globalBlock, http(api.authentication.resetPassword)` |
| GET | /ghost/api/admin/authentication/setup | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:292 | `http(api.authentication.isSetup)` |
| POST | /ghost/api/admin/authentication/setup | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:290 | `http(api.authentication.setup)` |
| PUT | /ghost/api/admin/authentication/setup | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:291 | `mw.authAdminApi, http(api.authentication.updateSetup)` |
| GET | /ghost/api/admin/automated_emails | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:188 | `mw.authAdminApi, http(api.automatedEmails.browse)` |
| POST | /ghost/api/admin/automated_emails | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:190 | `mw.authAdminApi, http(api.automatedEmails.add)` |
| DELETE | /ghost/api/admin/automated_emails/:id | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:192 | `mw.authAdminApi, http(api.automatedEmails.destroy)` |
| GET | /ghost/api/admin/automated_emails/:id | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:189 | `mw.authAdminApi, http(api.automatedEmails.read)` |
| PUT | /ghost/api/admin/automated_emails/:id | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:191 | `mw.authAdminApi, http(api.automatedEmails.edit)` |
| POST | /ghost/api/admin/automated_emails/:id/test | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:193 | `shared.middleware.brute.previewEmailLimiter, mw.authAdminApi, http(api.automatedEmails.sendTestEmail)` |
| GET | /ghost/api/admin/comments | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:46 | `mw.authAdminApi, http(api.comments.browseAll)` |
| POST | /ghost/api/admin/comments | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:52 | `mw.authAdminApi, http(api.comments.add)` |
| GET | /ghost/api/admin/comments/:id | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:47 | `mw.authAdminApi, http(api.commentReplies.read)` |
| PUT | /ghost/api/admin/comments/:id | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:53 | `mw.authAdminApi, http(api.comments.edit)` |
| GET | /ghost/api/admin/comments/:id/likes | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:50 | `mw.authAdminApi, http(api.commentLikes.browse)` |
| GET | /ghost/api/admin/comments/:id/replies | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:48 | `mw.authAdminApi, http(api.commentReplies.browse)` |
| GET | /ghost/api/admin/comments/:id/reports | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:49 | `mw.authAdminApi, http(api.commentReports.browse)` |
| GET | /ghost/api/admin/comments/post/:post_id | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:51 | `mw.authAdminApi, http(api.comments.browse)` |
| GET | /ghost/api/admin/config | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:24 | `mw.authAdminApi, http(api.config.read)` |
| GET | /ghost/api/admin/config/featurebase | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:25 | `mw.authAdminApi, http(api.config.featurebase)` |
| GET | /ghost/api/admin/custom_theme_settings | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:373 | `mw.authAdminApi, http(api.customThemeSettings.browse)` |
| PUT | /ghost/api/admin/custom_theme_settings | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:374 | `mw.authAdminApi, http(api.customThemeSettings.edit)` |
| DELETE | /ghost/api/admin/db | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:247 | `mw.authAdminApi, http(api.db.deleteAllContent)` |
| GET | /ghost/api/admin/db | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:240 | `mw.authAdminApi, http(api.db.exportContent)` |
| POST | /ghost/api/admin/db | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:241 | `mw.authAdminApi, apiMw.upload.single('importfile'), apiMw.upload.validation({type: 'db'}), http(api.db.importContent)` |
| POST | /ghost/api/admin/db/backup | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:248 | `mw.authAdminApi, http(api.db.backupContent)` |
| POST | /ghost/api/admin/db/media/inline | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:253 | `mw.authAdminApi, http(api.db.inlineMedia)` |
| GET | /ghost/api/admin/email_previews/posts/:id | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:351 | `mw.authAdminApi, http(api.email_previews.read)` |
| POST | /ghost/api/admin/email_previews/posts/:id | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:353 | `shared.middleware.brute.previewEmailLimiter, mw.authAdminApi, http(api.email_previews.sendTestEmail)` |
| GET | /ghost/api/admin/emails | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:356 | `mw.authAdminApi, http(api.emails.browse)` |
| GET | /ghost/api/admin/emails/:id | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:357 | `mw.authAdminApi, http(api.emails.read)` |
| GET | /ghost/api/admin/emails/:id/analytics | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:361 | `mw.authAdminApi, http(api.emails.analyticsStatus)` |
| PUT | /ghost/api/admin/emails/:id/analytics | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:362 | `mw.authAdminApi, http(api.emails.scheduleAnalytics)` |
| GET | /ghost/api/admin/emails/:id/batches | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:359 | `mw.authAdminApi, http(api.emails.browseBatches)` |
| GET | /ghost/api/admin/emails/:id/recipient-failures | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:360 | `mw.authAdminApi, http(api.emails.browseFailures)` |
| PUT | /ghost/api/admin/emails/:id/retry | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:358 | `mw.authAdminApi, http(api.emails.retry)` |
| DELETE | /ghost/api/admin/emails/analytics | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:363 | `mw.authAdminApi, http(api.emails.cancelScheduledAnalytics)` |
| GET | /ghost/api/admin/explore | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:28 | `mw.authAdminApi, http(api.explore.read)` |
| GET | /ghost/api/admin/featurebase/token | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:265 | `mw.authAdminApi, http(api.featurebase.token)` |
| GET | /ghost/api/admin/feedback/:id | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:397 | `mw.authAdminApi, http(api.feedbackMembers.browse)` |
| POST | /ghost/api/admin/files/upload | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:318 | `mw.authAdminApi, apiMw.upload.single('file'), http(api.files.upload)` |
| GET | /ghost/api/admin/identities | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:279 | `mw.authAdminApi, http(api.identities.read)` |
| POST | /ghost/api/admin/images/upload | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:296 | `mw.authAdminApi, apiMw.upload.single('file'), apiMw.upload.validation({type: 'images'}), http(api.images.upload)` |
| GET | /ghost/api/admin/incoming_recommendations | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:394 | `mw.authAdminApi, http(api.incomingRecommendations.browse)` |
| GET | /ghost/api/admin/integrations | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:68 | `mw.authAdminApi, http(api.integrations.browse)` |
| POST | /ghost/api/admin/integrations | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:70 | `mw.authAdminApi, http(api.integrations.add)` |
| DELETE | /ghost/api/admin/integrations/:id | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:73 | `mw.authAdminApi, http(api.integrations.destroy)` |
| GET | /ghost/api/admin/integrations/:id | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:69 | `mw.authAdminApi, http(api.integrations.read)` |
| PUT | /ghost/api/admin/integrations/:id | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:72 | `mw.authAdminApi, http(api.integrations.edit)` |
| POST | /ghost/api/admin/integrations/:id/api_key/:keyid/refresh | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:71 | `mw.authAdminApi, http(api.integrations.edit)` |
| GET | /ghost/api/admin/invites | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:325 | `mw.authAdminApi, http(api.invites.browse)` |
| POST | /ghost/api/admin/invites | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:327 | `mw.authAdminApi, http(api.invites.add)` |
| DELETE | /ghost/api/admin/invites/:id | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:328 | `mw.authAdminApi, http(api.invites.destroy)` |
| GET | /ghost/api/admin/invites/:id | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:326 | `mw.authAdminApi, http(api.invites.read)` |
| GET | /ghost/api/admin/labels | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:180 | `mw.authAdminApi, http(api.labels.browse)` |
| POST | /ghost/api/admin/labels | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:183 | `mw.authAdminApi, http(api.labels.add)` |
| DELETE | /ghost/api/admin/labels/:id | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:185 | `mw.authAdminApi, http(api.labels.destroy)` |
| GET | /ghost/api/admin/labels/:id | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:181 | `mw.authAdminApi, http(api.labels.read)` |
| PUT | /ghost/api/admin/labels/:id | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:184 | `mw.authAdminApi, http(api.labels.edit)` |
| GET | /ghost/api/admin/labels/slug/:slug | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:182 | `mw.authAdminApi, http(api.labels.read)` |
| GET | /ghost/api/admin/links | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:382 | `mw.authAdminApi, http(api.links.browse)` |
| PUT | /ghost/api/admin/links/bulk | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:383 | `mw.authAdminApi, http(api.links.bulkEdit)` |
| PUT | /ghost/api/admin/media/thumbnail/upload | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:310 | `mw.authAdminApi, apiMw.upload.single('file'), apiMw.upload.validation({type: 'images'}), http(api.media.uploadThumbnail)` |
| POST | /ghost/api/admin/media/upload | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:304 | `mw.authAdminApi, apiMw.upload.media('file', 'thumbnail'), apiMw.upload.mediaValidation({type: 'media'}), http(api.media.upload)` |
| DELETE | /ghost/api/admin/members | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:123 | `mw.authAdminApi, http(api.members.bulkDestroy)` |
| GET | /ghost/api/admin/members | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:121 | `mw.authAdminApi, http(api.members.browse)` |
| POST | /ghost/api/admin/members | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:122 | `mw.authAdminApi, http(api.members.add)` |
| DELETE | /ghost/api/admin/members/:id | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:148 | `mw.authAdminApi, http(api.members.destroy)` |
| GET | /ghost/api/admin/members/:id | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:146 | `mw.authAdminApi, http(api.members.read)` |
| PUT | /ghost/api/admin/members/:id | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:147 | `mw.authAdminApi, http(api.members.edit)` |
| POST | /ghost/api/admin/members/:id/commenting/disable | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:157 | `mw.authAdminApi, http(api.memberCommenting.disable)` |
| POST | /ghost/api/admin/members/:id/commenting/enable | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:158 | `mw.authAdminApi, http(api.memberCommenting.enable)` |
| DELETE | /ghost/api/admin/members/:id/sessions | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:149 | `mw.authAdminApi, http(api.members.logout)` |
| GET | /ghost/api/admin/members/:id/signin_urls | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:155 | `mw.authAdminApi, http(api.memberSigninUrls.read)` |
| POST | /ghost/api/admin/members/:id/subscriptions | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:152 | `mw.authAdminApi, http(api.members.createSubscription)` |
| PUT | /ghost/api/admin/members/:id/subscriptions/:subscription_id | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:153 | `mw.authAdminApi, http(api.members.editSubscription)` |
| DELETE | /ghost/api/admin/members/:id/suppression | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:150 | `mw.authAdminApi, http(api.members.deleteEmailSuppression)` |
| PUT | /ghost/api/admin/members/bulk | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:124 | `mw.authAdminApi, http(api.members.bulkEdit)` |
| GET | /ghost/api/admin/members/events | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:134 | `mw.authAdminApi, http(api.members.activityFeed)` |
| GET | /ghost/api/admin/members/stats/count | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:131 | `mw.authAdminApi, http(api.members.memberStats)` |
| GET | /ghost/api/admin/members/stats/mrr | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:132 | `mw.authAdminApi, http(api.members.mrrStats)` |
| GET | /ghost/api/admin/members/stripe_connect | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:144 | `mw.authAdminApi, http(api.membersStripeConnect.auth)` |
| GET | /ghost/api/admin/members/upload | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:136 | `mw.authAdminApi, http(api.members.exportCSV)` |
| POST | /ghost/api/admin/members/upload | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:137 | `mw.authAdminApi, apiMw.upload.single('membersfile'), apiMw.upload.validation({type: 'members'}), http(api.members.importCSV)` |
| GET | /ghost/api/admin/mentions | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:43 | `mw.authAdminApi, http(api.mentions.browse)` |
| GET | /ghost/api/admin/newsletters | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:376 | `mw.authAdminApi, http(api.newsletters.browse)` |
| POST | /ghost/api/admin/newsletters | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:378 | `mw.authAdminApi, http(api.newsletters.add)` |
| GET | /ghost/api/admin/newsletters/:id | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:377 | `mw.authAdminApi, http(api.newsletters.read)` |
| PUT | /ghost/api/admin/newsletters/:id | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:380 | `mw.authAdminApi, http(api.newsletters.edit)` |
| PUT | /ghost/api/admin/newsletters/verifications | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:379 | `mw.authAdminApi, http(api.newsletters.verifyPropertyUpdate)` |
| GET | /ghost/api/admin/notifications | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:235 | `mw.authAdminApi, http(api.notifications.browse)` |
| POST | /ghost/api/admin/notifications | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:236 | `mw.authAdminApi, http(api.notifications.add)` |
| DELETE | /ghost/api/admin/notifications/:notification_id | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:237 | `mw.authAdminApi, http(api.notifications.destroy)` |
| GET | /ghost/api/admin/oembed | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:345 | `mw.authAdminApi, http(api.oembed.read)` |
| GET | /ghost/api/admin/offers | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:126 | `mw.authAdminApi, http(api.offers.browse)` |
| POST | /ghost/api/admin/offers | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:127 | `mw.authAdminApi, http(api.offers.add)` |
| GET | /ghost/api/admin/offers/:id | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:128 | `mw.authAdminApi, http(api.offers.read)` |
| PUT | /ghost/api/admin/offers/:id | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:129 | `mw.authAdminApi, http(api.offers.edit)` |
| DELETE | /ghost/api/admin/pages | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:57 | `mw.authAdminApi, http(api.pages.bulkDestroy)` |
| GET | /ghost/api/admin/pages | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:56 | `mw.authAdminApi, http(api.pages.browse)` |
| POST | /ghost/api/admin/pages | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:59 | `mw.authAdminApi, http(api.pages.add)` |
| DELETE | /ghost/api/admin/pages/:id | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:63 | `mw.authAdminApi, http(api.pages.destroy)` |
| GET | /ghost/api/admin/pages/:id | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:60 | `mw.authAdminApi, http(api.pages.read)` |
| PUT | /ghost/api/admin/pages/:id | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:62 | `mw.authAdminApi, http(api.pages.edit)` |
| POST | /ghost/api/admin/pages/:id/copy | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:64 | `mw.authAdminApi, http(api.pages.copy)` |
| PUT | /ghost/api/admin/pages/bulk | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:58 | `mw.authAdminApi, http(api.pages.bulkEdit)` |
| GET | /ghost/api/admin/pages/slug/:slug | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:61 | `mw.authAdminApi, http(api.pages.read)` |
| DELETE | /ghost/api/admin/posts | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:35 | `mw.authAdminApi, http(api.posts.bulkDestroy)` |
| GET | /ghost/api/admin/posts | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:31 | `mw.authAdminApi, http(api.posts.browse)` |
| POST | /ghost/api/admin/posts | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:34 | `mw.authAdminApi, http(api.posts.add)` |
| DELETE | /ghost/api/admin/posts/:id | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:40 | `mw.authAdminApi, http(api.posts.destroy)` |
| GET | /ghost/api/admin/posts/:id | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:37 | `mw.authAdminApi, http(api.posts.read)` |
| PUT | /ghost/api/admin/posts/:id | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:39 | `mw.authAdminApi, http(api.posts.edit)` |
| POST | /ghost/api/admin/posts/:id/copy | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:41 | `mw.authAdminApi, http(api.posts.copy)` |
| PUT | /ghost/api/admin/posts/bulk | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:36 | `mw.authAdminApi, http(api.posts.bulkEdit)` |
| GET | /ghost/api/admin/posts/export | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:32 | `mw.authAdminApi, http(api.posts.exportCSV)` |
| GET | /ghost/api/admin/posts/slug/:slug | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:38 | `mw.authAdminApi, http(api.posts.read)` |
| GET | /ghost/api/admin/recommendations | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:386 | `mw.authAdminApi, http(api.recommendations.browse)` |
| POST | /ghost/api/admin/recommendations | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:388 | `mw.authAdminApi, http(api.recommendations.add)` |
| DELETE | /ghost/api/admin/recommendations/:id | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:391 | `mw.authAdminApi, http(api.recommendations.destroy)` |
| GET | /ghost/api/admin/recommendations/:id | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:387 | `mw.authAdminApi, http(api.recommendations.read)` |
| PUT | /ghost/api/admin/recommendations/:id | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:390 | `mw.authAdminApi, http(api.recommendations.edit)` |
| POST | /ghost/api/admin/recommendations/check | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:389 | `mw.authAdminApi, http(api.recommendations.check)` |
| GET | /ghost/api/admin/redirects/download | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:331 | `mw.authAdminApi, http(api.redirects.download)` |
| POST | /ghost/api/admin/redirects/upload | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:332 | `mw.authAdminApi, apiMw.upload.single('redirects'), apiMw.upload.validation({type: 'redirects'}), http(api.redirects.upload)` |
| GET | /ghost/api/admin/roles | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:196 | `mw.authAdminApi, http(api.roles.browse)` |
| PUT | /ghost/api/admin/schedules/:resource/:id | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:76 | `mw.authAdminApiWithUrl, http(api.schedules.publish)` |
| GET | /ghost/api/admin/search-index/pages | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:401 | `mw.authAdminApi, http(api.searchIndex.fetchPages)` |
| GET | /ghost/api/admin/search-index/posts | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:400 | `mw.authAdminApi, http(api.searchIndex.fetchPosts)` |
| GET | /ghost/api/admin/search-index/tags | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:402 | `mw.authAdminApi, http(api.searchIndex.fetchTags)` |
| GET | /ghost/api/admin/search-index/users | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:403 | `mw.authAdminApi, http(api.searchIndex.fetchUsers)` |
| DELETE | /ghost/api/admin/session | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:274 | `mw.authAdminApi, http(api.session.delete)` |
| POST | /ghost/api/admin/session | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:269 | `shared.middleware.brute.globalBlock, shared.middleware.brute.userLogin, http(api.session.add)` |
| POST | /ghost/api/admin/session/verify | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:275 | `shared.middleware.brute.sendVerificationCode, http(api.session.sendVerification)` |
| PUT | /ghost/api/admin/session/verify | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:276 | `shared.middleware.brute.userVerification, http(api.session.verify)` |
| GET | /ghost/api/admin/settings | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:87 | `mw.authAdminApi, http(api.settings.browse)` |
| PUT | /ghost/api/admin/settings | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:88 | `mw.authAdminApi, http(api.settings.edit)` |
| GET | /ghost/api/admin/settings/routes/yaml | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:79 | `mw.authAdminApi, http(api.settings.download)` |
| POST | /ghost/api/admin/settings/routes/yaml | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:80 | `mw.authAdminApi, apiMw.upload.single('routes'), apiMw.upload.validation({type: 'routes'}), http(api.settings.upload)` |
| DELETE | /ghost/api/admin/settings/stripe/connect | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:90 | `mw.authAdminApi, http(api.settings.disconnectStripeConnectIntegration)` |
| PUT | /ghost/api/admin/settings/verifications | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:89 | `mw.authAdminApi, http(api.settings.verifyKeyUpdate)` |
| GET | /ghost/api/admin/site | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:21 | `mw.publicAdminApi, http(api.site.read)` |
| POST | /ghost/api/admin/slack/test | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:259 | `mw.authAdminApi, http(api.slack.sendTest)` |
| GET | /ghost/api/admin/slugs/:type/:name | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:199 | `mw.authAdminApi, http(api.slugs.generate)` |
| GET | /ghost/api/admin/slugs/:type/:name/:id | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:200 | `mw.authAdminApi, http(api.slugs.generate)` |
| GET | /ghost/api/admin/snippets | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:366 | `mw.authAdminApi, http(api.snippets.browse)` |
| POST | /ghost/api/admin/snippets | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:368 | `mw.authAdminApi, http(api.snippets.add)` |
| DELETE | /ghost/api/admin/snippets/:id | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:370 | `mw.authAdminApi, http(api.snippets.destroy)` |
| GET | /ghost/api/admin/snippets/:id | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:367 | `mw.authAdminApi, http(api.snippets.read)` |
| PUT | /ghost/api/admin/snippets/:id | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:369 | `mw.authAdminApi, http(api.snippets.edit)` |
| GET | /ghost/api/admin/stats/member_count | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:161 | `mw.authAdminApi, http(api.stats.memberCountHistory)` |
| GET | /ghost/api/admin/stats/mrr | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:162 | `mw.authAdminApi, http(api.stats.mrr)` |
| GET | /ghost/api/admin/stats/newsletter-basic-stats | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:170 | `mw.authAdminApi, http(api.stats.newsletterBasicStats)` |
| GET | /ghost/api/admin/stats/newsletter-click-stats | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:171 | `mw.authAdminApi, http(api.stats.newsletterClickStats)` |
| GET | /ghost/api/admin/stats/newsletter-stats | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:169 | `mw.authAdminApi, http(api.stats.newsletterStats)` |
| POST | /ghost/api/admin/stats/posts-member-counts | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:177 | `mw.authAdminApi, http(api.stats.postsMemberCounts)` |
| POST | /ghost/api/admin/stats/posts-visitor-counts | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:176 | `mw.authAdminApi, http(api.stats.postsVisitorCounts)` |
| GET | /ghost/api/admin/stats/posts/:id/growth | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:174 | `mw.authAdminApi, http(api.stats.postGrowthStats)` |
| GET | /ghost/api/admin/stats/posts/:id/stats | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:165 | `mw.authAdminApi, http(api.stats.postStats)` |
| GET | /ghost/api/admin/stats/posts/:id/top-referrers | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:173 | `mw.authAdminApi, http(api.stats.postReferrers)` |
| GET | /ghost/api/admin/stats/referrers | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:164 | `mw.authAdminApi, http(api.stats.referrersHistory)` |
| GET | /ghost/api/admin/stats/subscriber-count | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:172 | `mw.authAdminApi, http(api.stats.subscriberCount)` |
| GET | /ghost/api/admin/stats/subscriptions | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:163 | `mw.authAdminApi, http(api.stats.subscriptions)` |
| GET | /ghost/api/admin/stats/top-content | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:168 | `mw.authAdminApi, http(api.stats.topContent)` |
| GET | /ghost/api/admin/stats/top-posts | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:166 | `mw.authAdminApi, http(api.stats.topPosts)` |
| GET | /ghost/api/admin/stats/top-posts-views | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:167 | `mw.authAdminApi, http(api.stats.topPostsViews)` |
| GET | /ghost/api/admin/stats/top-sources-growth | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:175 | `mw.authAdminApi, http(api.stats.topSourcesGrowth)` |
| GET | /ghost/api/admin/tags | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:107 | `mw.authAdminApi, http(api.tags.browse)` |
| POST | /ghost/api/admin/tags | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:110 | `mw.authAdminApi, http(api.tags.add)` |
| DELETE | /ghost/api/admin/tags/:id | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:112 | `mw.authAdminApi, http(api.tags.destroy)` |
| GET | /ghost/api/admin/tags/:id | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:108 | `mw.authAdminApi, http(api.tags.read)` |
| PUT | /ghost/api/admin/tags/:id | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:111 | `mw.authAdminApi, http(api.tags.edit)` |
| GET | /ghost/api/admin/tags/slug/:slug | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:109 | `mw.authAdminApi, http(api.tags.read)` |
| GET | /ghost/api/admin/themes | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:203 | `mw.authAdminApi, http(api.themes.browse)` |
| DELETE | /ghost/api/admin/themes/:name | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:229 | `mw.authAdminApi, http(api.themes.destroy)` |
| PUT | /ghost/api/admin/themes/:name/activate | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:224 | `mw.authAdminApi, http(api.themes.activate)` |
| GET | /ghost/api/admin/themes/:name/download | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:205 | `mw.authAdminApi, http(api.themes.download)` |
| GET | /ghost/api/admin/themes/active | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:210 | `mw.authAdminApi, http(api.themes.readActive)` |
| POST | /ghost/api/admin/themes/install | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:222 | `mw.authAdminApi, http(api.themes.install)` |
| POST | /ghost/api/admin/themes/upload | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:215 | `mw.authAdminApi, apiMw.upload.single('file'), apiMw.upload.validation({type: 'themes'}), http(api.themes.upload)` |
| GET | /ghost/api/admin/tiers | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:115 | `mw.authAdminApi, http(api.tiers.browse)` |
| POST | /ghost/api/admin/tiers | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:116 | `mw.authAdminApi, http(api.tiers.add)` |
| GET | /ghost/api/admin/tiers/:id | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:117 | `mw.authAdminApi, http(api.tiers.read)` |
| PUT | /ghost/api/admin/tiers/:id | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:118 | `mw.authAdminApi, http(api.tiers.edit)` |
| GET | /ghost/api/admin/tinybird/token | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:262 | `mw.authAdminApi, http(api.tinybird.token)` |
| GET | /ghost/api/admin/users | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:93 | `mw.authAdminApi, http(api.users.browse)` |
| DELETE | /ghost/api/admin/users/:id | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:104 | `mw.authAdminApi, http(api.users.destroy)` |
| GET | /ghost/api/admin/users/:id | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:94 | `mw.authAdminApi, http(api.users.read)` |
| PUT | /ghost/api/admin/users/:id | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:102 | `mw.authAdminApi, http(api.users.edit)` |
| GET | /ghost/api/admin/users/:id/token | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:98 | `mw.authAdminApi, http(api.users.readToken)` |
| PUT | /ghost/api/admin/users/:id/token | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:103 | `mw.authAdminApi, http(api.users.regenerateToken)` |
| GET | /ghost/api/admin/users/email/:email | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:97 | `mw.authAdminApi, http(api.users.read)` |
| PUT | /ghost/api/admin/users/owner | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:101 | `mw.authAdminApi, http(api.users.transferOwnership)` |
| PUT | /ghost/api/admin/users/password | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:100 | `mw.authAdminApi, http(api.users.changePassword)` |
| GET | /ghost/api/admin/users/slug/:slug | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:95 | `mw.authAdminApi, http(api.users.read)` |
| POST | /ghost/api/admin/webhooks | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:340 | `mw.authAdminApi, http(api.webhooks.add)` |
| DELETE | /ghost/api/admin/webhooks/:id | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:342 | `mw.authAdminApi, http(api.webhooks.destroy)` |
| PUT | /ghost/api/admin/webhooks/:id | admin_api | ghost/core/core/server/web/api/endpoints/admin/routes.js:341 | `mw.authAdminApi, http(api.webhooks.edit)` |
| GET | /ghost/api/block/:seconds | testmode | ghost/core/core/server/web/api/testmode/routes.js:101 | `(req, res) => { const seconds = parseInt(req.params.seconds, 10` |
| GET | /ghost/api/content/authors | content_api | ghost/core/core/server/web/api/endpoints/content/routes.js:27 | `mw.authenticatePublic, http(api.authorsPublic.browse)` |
| GET | /ghost/api/content/authors/:id | content_api | ghost/core/core/server/web/api/endpoints/content/routes.js:28 | `mw.authenticatePublic, http(api.authorsPublic.read)` |
| GET | /ghost/api/content/authors/slug/:slug | content_api | ghost/core/core/server/web/api/endpoints/content/routes.js:29 | `mw.authenticatePublic, http(api.authorsPublic.read)` |
| GET | /ghost/api/content/newsletters | content_api | ghost/core/core/server/web/api/endpoints/content/routes.js:40 | `mw.authenticatePublic, http(api.newslettersPublic.browse)` |
| GET | /ghost/api/content/offers/:id | content_api | ghost/core/core/server/web/api/endpoints/content/routes.js:42 | `mw.authenticatePublic, http(api.offersPublic.read)` |
| GET | /ghost/api/content/pages | content_api | ghost/core/core/server/web/api/endpoints/content/routes.js:22 | `mw.authenticatePublic, http(api.pagesPublic.browse)` |
| GET | /ghost/api/content/pages/:id | content_api | ghost/core/core/server/web/api/endpoints/content/routes.js:23 | `mw.authenticatePublic, http(api.pagesPublic.read)` |
| GET | /ghost/api/content/pages/slug/:slug | content_api | ghost/core/core/server/web/api/endpoints/content/routes.js:24 | `mw.authenticatePublic, http(api.pagesPublic.read)` |
| GET | /ghost/api/content/posts | content_api | ghost/core/core/server/web/api/endpoints/content/routes.js:17 | `mw.authenticatePublic, http(api.postsPublic.browse)` |
| GET | /ghost/api/content/posts/:id | content_api | ghost/core/core/server/web/api/endpoints/content/routes.js:18 | `mw.authenticatePublic, http(api.postsPublic.read)` |
| GET | /ghost/api/content/posts/slug/:slug | content_api | ghost/core/core/server/web/api/endpoints/content/routes.js:19 | `mw.authenticatePublic, http(api.postsPublic.read)` |
| GET | /ghost/api/content/recommendations | content_api | ghost/core/core/server/web/api/endpoints/content/routes.js:45 | `mw.authenticatePublic, http(api.recommendationsPublic.browse)` |
| GET | /ghost/api/content/search-index/authors | content_api | ghost/core/core/server/web/api/endpoints/content/routes.js:49 | `mw.authenticatePublic, http(api.searchIndexPublic.fetchAuthors)` |
| GET | /ghost/api/content/search-index/posts | content_api | ghost/core/core/server/web/api/endpoints/content/routes.js:48 | `mw.authenticatePublic, http(api.searchIndexPublic.fetchPosts)` |
| GET | /ghost/api/content/search-index/tags | content_api | ghost/core/core/server/web/api/endpoints/content/routes.js:50 | `mw.authenticatePublic, http(api.searchIndexPublic.fetchTags)` |
| GET | /ghost/api/content/settings | content_api | ghost/core/core/server/web/api/endpoints/content/routes.js:37 | `mw.authenticatePublic, http(api.publicSettings.browse)` |
| GET | /ghost/api/content/tags | content_api | ghost/core/core/server/web/api/endpoints/content/routes.js:32 | `mw.authenticatePublic, http(api.tagsPublic.browse)` |
| GET | /ghost/api/content/tags/:id | content_api | ghost/core/core/server/web/api/endpoints/content/routes.js:33 | `mw.authenticatePublic, http(api.tagsPublic.read)` |
| GET | /ghost/api/content/tags/slug/:slug | content_api | ghost/core/core/server/web/api/endpoints/content/routes.js:34 | `mw.authenticatePublic, http(api.tagsPublic.read)` |
| GET | /ghost/api/content/tiers | content_api | ghost/core/core/server/web/api/endpoints/content/routes.js:41 | `mw.authenticatePublic, http(api.tiersPublic.browse)` |
| GET | /ghost/api/drop | testmode | ghost/core/core/server/web/api/testmode/routes.js:113 | `() => { // do nothing and wait for request to drop // eslint-disable-next-line no-console console.log('Request received but not responding'` |
| GET | /ghost/api/job/:timeout | testmode | ghost/core/core/server/web/api/testmode/routes.js:24 | `(req, res) => { if (!req.params \|\| !req.params.timeout) { return res.sendStatus(200` |
| GET | /ghost/api/oneoff/:name | testmode | ghost/core/core/server/web/api/testmode/routes.js:47 | `(req, res) => { logging.info('Create Slow Job with timeout of', req.params.name` |
| GET | /ghost/api/schedule/:schedule/:name*? | testmode | ghost/core/core/server/web/api/testmode/routes.js:61 | `(req, res) => { if (!req.params.schedule) { return res.sendStatus(400, 'schedule parameter cannot be mepty'` |
| GET | /ghost/api/slow/:timeout | testmode | ghost/core/core/server/web/api/testmode/routes.js:13 | `(req, res) => { if (!req.params \|\| !req.params.timeout) { return res.sendStatus(200` |
| GET | /members/api/announcement | announcement | ghost/core/core/server/web/announcement/routes.js:15 | `http(api.announcements.browse)` |
| GET | /members/api/comments | comments | ghost/core/core/server/web/comments/routes.js:49 | `http(api.commentsMembers.browse)` |
| POST | /members/api/comments | comments | ghost/core/core/server/web/comments/routes.js:55 | `checkMemberCommenting, http(api.commentsMembers.add)` |
| DELETE | /members/api/comments/:id | comments | ghost/core/core/server/web/comments/routes.js:57 | `checkMemberCommenting, http(api.commentsMembers.destroy)` |
| GET | /members/api/comments/:id | comments | ghost/core/core/server/web/comments/routes.js:51 | `http(api.commentsMembers.read)` |
| PUT | /members/api/comments/:id | comments | ghost/core/core/server/web/comments/routes.js:56 | `checkMemberCommenting, http(api.commentsMembers.edit)` |
| DELETE | /members/api/comments/:id/like | comments | ghost/core/core/server/web/comments/routes.js:59 | `checkMemberCommenting, http(api.commentsMembers.unlike)` |
| POST | /members/api/comments/:id/like | comments | ghost/core/core/server/web/comments/routes.js:58 | `checkMemberCommenting, http(api.commentsMembers.like)` |
| GET | /members/api/comments/:id/replies | comments | ghost/core/core/server/web/comments/routes.js:52 | `http(api.commentsMembers.replies)` |
| POST | /members/api/comments/:id/report | comments | ghost/core/core/server/web/comments/routes.js:62 | `http(api.commentsMembers.report)` |
| GET | /members/api/comments/counts | comments | ghost/core/core/server/web/comments/routes.js:41 | `countsCache, http(api.commentsMembers.counts)` |
| GET | /members/api/comments/post/:post_id | comments | ghost/core/core/server/web/comments/routes.js:50 | `http(api.commentsMembers.browse)` |
| POST | /members/api/create-stripe-billing-portal-session | members | ghost/core/core/server/web/members/app.js:110 | `function lazyCreateBillingPortalSessionMw(req, res, next) { return membersService.api.middleware.createBillingPortalSession(req, res, next` |
| POST | /members/api/create-stripe-checkout-session | members | ghost/core/core/server/web/members/app.js:104 | `function lazyCreateCheckoutSessionMw(req, res, next) { return membersService.api.middleware.createCheckoutSession(req, res, next` |
| POST | /members/api/create-stripe-update-session | members | ghost/core/core/server/web/members/app.js:107 | `function lazyCreateCheckoutSetupSessionMw(req, res, next) { return membersService.api.middleware.createCheckoutSetupSession(req, res, next` |
| POST | /members/api/feedback | members | ghost/core/core/server/web/members/app.js:124 | `labs.enabledMiddleware('audienceFeedback'), bodyParser.json({limit: '50mb'}), middleware.loadMemberSession, middleware.authMemberByUuid, http(api.feedbackMembers.add)` |
| GET | /members/api/integrity-token | members | ghost/core/core/server/web/members/app.js:78 | `middleware.createIntegrityToken` |
| GET | /members/api/member | members | ghost/core/core/server/web/members/app.js:58 | `middleware.loadMemberSession, middleware.accessInfoSession, middleware.getMemberData` |
| GET | /members/api/member | members | ghost/core/core/server/web/members/app.js:60 | `middleware.getMemberData` |
| PUT | /members/api/member | members | ghost/core/core/server/web/members/app.js:63 | `bodyParser.json({limit: '50mb'}), middleware.updateMemberData` |
| POST | /members/api/member/email | members | ghost/core/core/server/web/members/app.js:64 | `bodyParser.json({limit: '50mb'}), (req, res, next) => membersService.api.middleware.updateEmailAddress(req, res, next)` |
| GET | /members/api/member/newsletters | members | ghost/core/core/server/web/members/app.js:44 | `middleware.authMemberByUuid, middleware.getMemberNewsletters` |
| PUT | /members/api/member/newsletters | members | ghost/core/core/server/web/members/app.js:48 | `bodyParser.json({limit: '50mb'}), middleware.authMemberByUuid, middleware.updateMemberNewsletters` |
| POST | /members/api/member/offers | members | ghost/core/core/server/web/members/app.js:67 | `bodyParser.json(), function lazyGetMemberOffersMw(req, res, next) { return membersService.api.middleware.getMemberOffers(req, res, next` |
| DELETE | /members/api/member/suppression | members | ghost/core/core/server/web/members/app.js:72 | `middleware.deleteSuppression` |
| POST | /members/api/recommendations/:id/clicked | members | ghost/core/core/server/web/members/app.js:142 | `middleware.loadMemberSession, http(api.recommendationsPublic.trackClicked)` |
| POST | /members/api/recommendations/:id/subscribed | members | ghost/core/core/server/web/members/app.js:149 | `middleware.loadMemberSession, http(api.recommendationsPublic.trackSubscribed)` |
| POST | /members/api/send-magic-link | members | ghost/core/core/server/web/members/app.js:80 | `bodyParser.json(), middleware.verifyIntegrityToken, // Prevent brute forcing email addresses (user enumeration) shared.middleware.brute.membersAuthEnumeration, // Prevent brute forcing passwords for the same email address shared.middleware.brute.membersAuth, // NOTE: this is wrapped in a function to ensure we always go via the getter function lazySendMagicLinkMw(req, res, next) { return membersService.api.middleware.sendMagicLink(req, res, next` |
| DELETE | /members/api/session | members | ghost/core/core/server/web/members/app.js:76 | `bodyParser.json({limit: '5mb'}), middleware.deleteSession` |
| GET | /members/api/session | members | ghost/core/core/server/web/members/app.js:75 | `middleware.getIdentityToken` |
| GET | /members/api/site | members | ghost/core/core/server/web/members/app.js:160 | `http(api.site.read)` |
| PUT | /members/api/subscriptions/:id | members | ghost/core/core/server/web/members/app.js:113 | `function lazyUpdateSubscriptionMw(req, res, next) { return membersService.api.middleware.updateSubscription(req, res, next` |
| POST | /members/api/subscriptions/:id/apply-offer | members | ghost/core/core/server/web/members/app.js:116 | `function lazyApplyOfferMw(req, res, next) { return membersService.api.middleware.applyOfferToSubscription(req, res, next` |
| POST | /members/api/verify-otc | members | ghost/core/core/server/web/members/app.js:93 | `bodyParser.json(), middleware.verifyIntegrityToken, shared.middleware.brute.otcVerificationEnumeration, shared.middleware.brute.otcVerification, // NOTE: this is wrapped in a function to ensure we always go via the getter function lazyVerifyOTCMw(req, res, next) { return membersService.api.middleware.verifyOTC(req, res, next` |
| POST | /members/webhooks/stripe | members | ghost/core/core/server/web/members/app.js:38 | `bodyParser.raw({type: 'application/json'}), stripeService.webhookController.handle.bind(stripeService.webhookController)` |
| POST | /webmentions/receive | webmentions | ghost/core/core/server/web/webmentions/routes.js:21 | `bodyParser.urlencoded({extended: true, limit: '5mb'}), http(api.mentions.receive)` |
