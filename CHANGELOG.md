# Changelog

## [0.6.1](https://github.com/unfunco/terraform-aws-static-website/compare/v0.6.0...v0.6.1) (2027-01-01)


### ⚙️ Continuous integration

* Label PRs on pull_request instead of pull_request_target ([#68](https://github.com/unfunco/terraform-aws-static-website/issues/68)) ([0de5b23](https://github.com/unfunco/terraform-aws-static-website/commit/0de5b23d6f16b737962dbcf7be8d74b29d8743f0))
* Standardise Dependabot configuration ([#70](https://github.com/unfunco/terraform-aws-static-website/issues/70)) ([fb34613](https://github.com/unfunco/terraform-aws-static-website/commit/fb34613e6d4be456eaadf9399a538390bad35fae))


### 🧹 Miscellaneous

* Replace Dependabot reviewers with CODEOWNERS ([#64](https://github.com/unfunco/terraform-aws-static-website/issues/64)) ([d7c84cd](https://github.com/unfunco/terraform-aws-static-website/commit/d7c84cd5119e111dbf070a852a7e77396acb042d))
* Standardise changelog emoji sections ([#66](https://github.com/unfunco/terraform-aws-static-website/issues/66)) ([d278a80](https://github.com/unfunco/terraform-aws-static-website/commit/d278a8043f303ff901bddd6093338ae0e4d32600))
* Upgrade Terraform to v1.17.3 ([#67](https://github.com/unfunco/terraform-aws-static-website/issues/67)) ([6d59871](https://github.com/unfunco/terraform-aws-static-website/commit/6d598714fb41389e90a28fa567396977d53c04aa))
* Upgrade unfunco/meta workflows to v0.4.2 ([#69](https://github.com/unfunco/terraform-aws-static-website/issues/69)) ([906d0fb](https://github.com/unfunco/terraform-aws-static-website/commit/906d0fb19f0c3c2c9505c76284091eb9371b6993))

## [0.6.0](https://github.com/unfunco/terraform-aws-static-website/compare/v0.5.0...v0.6.0) (2026-11-14)


### 💡 New features

* Expire noncurrent versions of website objects ([#58](https://github.com/unfunco/terraform-aws-static-website/issues/58)) ([8a920e9](https://github.com/unfunco/terraform-aws-static-website/commit/8a920e9644339311e91f126b496d1a0e77859c5c))
* Send security headers and require TLS for bucket access ([#59](https://github.com/unfunco/terraform-aws-static-website/issues/59)) ([eeb3315](https://github.com/unfunco/terraform-aws-static-website/commit/eeb3315ea936d8ec794b70c847295b88695b7c36))
* Serve pretty URLs with a CloudFront Function ([#60](https://github.com/unfunco/terraform-aws-static-website/issues/60)) ([798218e](https://github.com/unfunco/terraform-aws-static-website/commit/798218edc3db80f0ea15eaea6882b17f69ba7b1c))
* Validate the certificate and create DNS records with Route 53 ([#61](https://github.com/unfunco/terraform-aws-static-website/issues/61)) ([8475c55](https://github.com/unfunco/terraform-aws-static-website/commit/8475c55943caa6fbfbb2800d6c6f0acc341a9343))


### 🐛 Bug fixes

* Deliver CloudFront and S3 access logs ([#57](https://github.com/unfunco/terraform-aws-static-website/issues/57)) ([c20e392](https://github.com/unfunco/terraform-aws-static-website/commit/c20e3926023fca917fa23b7328bdf0a8e69e07eb))
* Grant the CI policy what Terraform and deploys actually need ([#62](https://github.com/unfunco/terraform-aws-static-website/issues/62)) ([5c19c16](https://github.com/unfunco/terraform-aws-static-website/commit/5c19c16dfb07c6644bc935c9ee61aff212a498e2))
* Plan with create, logging and certificate options turned off ([#56](https://github.com/unfunco/terraform-aws-static-website/issues/56)) ([d99137f](https://github.com/unfunco/terraform-aws-static-website/commit/d99137f0ac9af880113918d3e56ec53b2edba884))
* Use the caller's AWS provider for CloudFront ([#55](https://github.com/unfunco/terraform-aws-static-website/issues/55)) ([adbfb51](https://github.com/unfunco/terraform-aws-static-website/commit/adbfb514c073a0422867cd97274017e7d63f614d))


### 🧹 Miscellaneous

* Adopt Meta v0.4.1 workflows ([#53](https://github.com/unfunco/terraform-aws-static-website/issues/53)) ([3da90b0](https://github.com/unfunco/terraform-aws-static-website/commit/3da90b0ef5b68a82f8cdf0f2022bc77b5f37b8df))
* Bump actions/checkout from 6.0.2 to 6.0.3 ([#42](https://github.com/unfunco/terraform-aws-static-website/issues/42)) ([2da22ca](https://github.com/unfunco/terraform-aws-static-website/commit/2da22ca143bacc4833ddb11913624325650898d2))
* Bump actions/checkout from 6.0.3 to 7.0.0 ([#43](https://github.com/unfunco/terraform-aws-static-website/issues/43)) ([45eda55](https://github.com/unfunco/terraform-aws-static-website/commit/45eda55ee3ab27b780e80e0886913bfe7e5f3d6c))
* Bump actions/checkout from 7.0.0 to 7.0.1 ([#44](https://github.com/unfunco/terraform-aws-static-website/issues/44)) ([1276446](https://github.com/unfunco/terraform-aws-static-website/commit/1276446602587b77416efe731c960c9c72500cd5))
* Bump googleapis/release-please-action from 4.4.0 to 4.4.1 ([#39](https://github.com/unfunco/terraform-aws-static-website/issues/39)) ([367b1b6](https://github.com/unfunco/terraform-aws-static-website/commit/367b1b6acda0b995fc0ec4f38c9b3ef35bb6f36a))
* Bump googleapis/release-please-action from 4.4.1 to 5.0.0 ([#40](https://github.com/unfunco/terraform-aws-static-website/issues/40)) ([7f254f1](https://github.com/unfunco/terraform-aws-static-website/commit/7f254f1f6826c69ec9cdd55f2f7aa5db71fe6bbe))
* Bump hashicorp/setup-terraform from 3 to 4 ([#36](https://github.com/unfunco/terraform-aws-static-website/issues/36)) ([808b364](https://github.com/unfunco/terraform-aws-static-website/commit/808b364720004cfec98687e32986c6626fcd97f8))
* Bump hashicorp/setup-terraform from 4.0.0 to 4.0.1 ([#41](https://github.com/unfunco/terraform-aws-static-website/issues/41)) ([902dcf4](https://github.com/unfunco/terraform-aws-static-website/commit/902dcf40f3b9a531da64fba2433ada06c68491e8))
* Lock GitHub Actions workflow dependencies ([#50](https://github.com/unfunco/terraform-aws-static-website/issues/50)) ([a77b697](https://github.com/unfunco/terraform-aws-static-website/commit/a77b69780a005cf32853f9553dfcbac685a067ac))
* Pin GitHub Actions ([#38](https://github.com/unfunco/terraform-aws-static-website/issues/38)) ([6cd6b77](https://github.com/unfunco/terraform-aws-static-website/commit/6cd6b77d3770fb4523c289d4941ee7151db9dc9b))
* Update unfunco/meta workflows to v0.2.0 ([#46](https://github.com/unfunco/terraform-aws-static-website/issues/46)) ([3a59418](https://github.com/unfunco/terraform-aws-static-website/commit/3a59418a3585a62f5bc83dab27c9fe40a87b358d))
* Update unfunco/meta workflows to v0.3.0 ([#47](https://github.com/unfunco/terraform-aws-static-website/issues/47)) ([6defc5f](https://github.com/unfunco/terraform-aws-static-website/commit/6defc5f5e8551c6979a7547060d760bcca4e2232))
* Upgrade Terraform CLI to 1.16.4 ([#48](https://github.com/unfunco/terraform-aws-static-website/issues/48)) ([871e831](https://github.com/unfunco/terraform-aws-static-website/commit/871e831a626e7b6f950ea79d10f693fc507f4928))
* Upgrade Terraform to v1.17.1 ([#52](https://github.com/unfunco/terraform-aws-static-website/issues/52)) ([46684e7](https://github.com/unfunco/terraform-aws-static-website/commit/46684e702c0650d8d6c035b3a3ef58da1e084d57))
* Upgrade Terraform to v1.17.2 ([#54](https://github.com/unfunco/terraform-aws-static-website/issues/54)) ([00308bb](https://github.com/unfunco/terraform-aws-static-website/commit/00308bb341466fa38f706215f6b9f8cc5b4f0eb1))
* Use shared Terraform verification workflow ([#45](https://github.com/unfunco/terraform-aws-static-website/issues/45)) ([bd041c8](https://github.com/unfunco/terraform-aws-static-website/commit/bd041c81b13dfed56c87ae0d3a648b8c99e684fe))

## [0.5.0](https://github.com/unfunco/terraform-aws-static-website/compare/v0.4.0...v0.5.0) (2026-02-15)


### 💡 New features

* Add support for custom origins and behaviour ([#29](https://github.com/unfunco/terraform-aws-static-website/issues/29)) ([d9bf8cd](https://github.com/unfunco/terraform-aws-static-website/commit/d9bf8cd85d7544626f214589f3536a8abfa24c08))
* Lock objects in the logs bucket by default ([#35](https://github.com/unfunco/terraform-aws-static-website/issues/35)) ([bb86a1e](https://github.com/unfunco/terraform-aws-static-website/commit/bb86a1e58dc692414b61b65e6ec13a34c9416502))


### 🐛 Bug fixes

* Never use the default CloudFront certificate ([#33](https://github.com/unfunco/terraform-aws-static-website/issues/33)) ([6d31edf](https://github.com/unfunco/terraform-aws-static-website/commit/6d31edfffe201d25ba1a149ce27a55bcf1939c5e))
* Update CI policy to include the log bucket ([#34](https://github.com/unfunco/terraform-aws-static-website/issues/34)) ([56b7758](https://github.com/unfunco/terraform-aws-static-website/commit/56b7758c75f3268c7e074c8ab00c54bffb5f0fb4))


### 🧹 Miscellaneous

* Document the CI policy module ([#31](https://github.com/unfunco/terraform-aws-static-website/issues/31)) ([340e5b3](https://github.com/unfunco/terraform-aws-static-website/commit/340e5b34d705c46478b26c7e634eae9a4d3e038b))

## [0.4.0](https://github.com/unfunco/terraform-aws-static-website/compare/v0.3.0...v0.4.0) (2026-02-08)


### 💡 New features

* Add an IAM policy for CI pipelines ([#27](https://github.com/unfunco/terraform-aws-static-website/issues/27)) ([f24c092](https://github.com/unfunco/terraform-aws-static-website/commit/f24c09263da1c889d2f662db64e2d8c16d2bfaf6))

## [0.3.0](https://github.com/unfunco/terraform-aws-static-website/compare/v0.2.0...v0.3.0) (2026-01-25)


### 💡 New features

* Add a force_destroy variable for S3 buckets ([#22](https://github.com/unfunco/terraform-aws-static-website/issues/22)) ([c5e48f8](https://github.com/unfunco/terraform-aws-static-website/commit/c5e48f8504b4ae53ba96dc5c23d880b428e18b5a))
* Add default index and error documents ([#15](https://github.com/unfunco/terraform-aws-static-website/issues/15)) ([0c641b6](https://github.com/unfunco/terraform-aws-static-website/commit/0c641b640a505b445b4aa51e83789973c37dd709))
* Allow custom log bucket target prefixes ([#19](https://github.com/unfunco/terraform-aws-static-website/issues/19)) ([dbec703](https://github.com/unfunco/terraform-aws-static-website/commit/dbec703df6aa2e7ce256360ab6d5b0d0e6fe86bf))
* Allow the ACM certificate ARN to be set ([#20](https://github.com/unfunco/terraform-aws-static-website/issues/20)) ([d6416d0](https://github.com/unfunco/terraform-aws-static-website/commit/d6416d0f93c1a0560dbc89c0cfc7e25ed2892dc1))
* Make more of CloudFront configurable ([#23](https://github.com/unfunco/terraform-aws-static-website/issues/23)) ([b492527](https://github.com/unfunco/terraform-aws-static-website/commit/b49252795eeddc8cbab580cc8f42c1485f7938b3))


### 🐛 Bug fixes

* Allow custom CloudFront distribution ARNs ([#18](https://github.com/unfunco/terraform-aws-static-website/issues/18)) ([8373f78](https://github.com/unfunco/terraform-aws-static-website/commit/8373f7815afbeb8a252195dd6a3f451b35affffd))
* Update references to non-existent S3 bucket ([#21](https://github.com/unfunco/terraform-aws-static-website/issues/21)) ([c971b3f](https://github.com/unfunco/terraform-aws-static-website/commit/c971b3f4a63d130a4d9c99310eb3016edd04a694))
* Update version numbers in the README ([#25](https://github.com/unfunco/terraform-aws-static-website/issues/25)) ([39b428e](https://github.com/unfunco/terraform-aws-static-website/commit/39b428eb872f05ba816ed4d867aa47537ab6b6b9))


### 🧹 Miscellaneous

* Add README badges ([#26](https://github.com/unfunco/terraform-aws-static-website/issues/26)) ([3a4bf49](https://github.com/unfunco/terraform-aws-static-website/commit/3a4bf49c4309f12d4711cd194b3a4c190d9ebed5))
* Configure regex to update version in README ([#24](https://github.com/unfunco/terraform-aws-static-website/issues/24)) ([851b58d](https://github.com/unfunco/terraform-aws-static-website/commit/851b58dc0a7e5c78e89daf49e6476cf1edfb0606))

## [0.2.0](https://github.com/unfunco/terraform-aws-static-website/compare/v0.1.0...v0.2.0) (2026-01-16)


### 💡 New features

* Add a dependabot configuration ([#6](https://github.com/unfunco/terraform-aws-static-website/issues/6)) ([44c4805](https://github.com/unfunco/terraform-aws-static-website/commit/44c4805bfebf6a0901145ccafbed00a9b9085281))
* Add create variable and configure resources ([#9](https://github.com/unfunco/terraform-aws-static-website/issues/9)) ([b768f9a](https://github.com/unfunco/terraform-aws-static-website/commit/b768f9ab696f068675e1446c42d90b52b1fd07b2))
* Improve best practices and security ([#10](https://github.com/unfunco/terraform-aws-static-website/issues/10)) ([cc4b7f1](https://github.com/unfunco/terraform-aws-static-website/commit/cc4b7f1f831728b42ea2732d06564668dfae59ad))


### 🐛 Bug fixes

* Set the automated release version to v0.2.0 ([#4](https://github.com/unfunco/terraform-aws-static-website/issues/4)) ([d7fab11](https://github.com/unfunco/terraform-aws-static-website/commit/d7fab115743bd2763a2d0e1729433e03dab70433))
* Set the log bucket default to an empty string ([#13](https://github.com/unfunco/terraform-aws-static-website/issues/13)) ([364f51e](https://github.com/unfunco/terraform-aws-static-website/commit/364f51e3e7dc5e463fc66b77212d4a41dd35bbac))
* Use BucketOwnerPreferred instead of Enforced ([#14](https://github.com/unfunco/terraform-aws-static-website/issues/14)) ([e916c30](https://github.com/unfunco/terraform-aws-static-website/commit/e916c30e73591c498bdc27b49313bbbd1656c098))


### 🧹 Miscellaneous

* Add a terraform-docs configuration ([#12](https://github.com/unfunco/terraform-aws-static-website/issues/12)) ([df9ebf6](https://github.com/unfunco/terraform-aws-static-website/commit/df9ebf6126a6c42db00dad3ddf5161e6baf97e25))
* Automate releases with release-please ([#2](https://github.com/unfunco/terraform-aws-static-website/issues/2)) ([82fc1e7](https://github.com/unfunco/terraform-aws-static-website/commit/82fc1e725e260227c5649864acce497b77886a12))
* Bump hashicorp/setup-terraform from 2 to 3 ([#7](https://github.com/unfunco/terraform-aws-static-website/issues/7)) ([9cef1db](https://github.com/unfunco/terraform-aws-static-website/commit/9cef1db3126bd304d64e993a01f0659cba0caed9))
* Improve the description in the README ([#11](https://github.com/unfunco/terraform-aws-static-website/issues/11)) ([ada742c](https://github.com/unfunco/terraform-aws-static-website/commit/ada742c2428447a06973dde077b49aa59b6fd26d))
* Upgrade providers and apply the MIT License ([#1](https://github.com/unfunco/terraform-aws-static-website/issues/1)) ([0c267cf](https://github.com/unfunco/terraform-aws-static-website/commit/0c267cf03597d601b51af391a634a86e6714196e))
