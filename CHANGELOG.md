# Changelog

All notable changes to this project will be documented in this file. See [standard-version](https://github.com/conventional-changelog/standard-version) for commit guidelines.

## [1.3.0](https://github.com/aws-actions/amazon-ecs-deploy-express-service/compare/v1.2.2...v1.3.0) (2026-12-17)


### Features

* add cpu-architecture input for ARM64 services ([#87](https://github.com/aws-actions/amazon-ecs-deploy-express-service/issues/87)) ([5fead26](https://github.com/aws-actions/amazon-ecs-deploy-express-service/commit/5fead26f286bd7fca8f8ef15bd9154ad57d3f0ee)), closes [#84](https://github.com/aws-actions/amazon-ecs-deploy-express-service/issues/84)
* support bring-your-own task definition via task-definition-arn ([#61](https://github.com/aws-actions/amazon-ecs-deploy-express-service/issues/61)) ([bcf295c](https://github.com/aws-actions/amazon-ecs-deploy-express-service/commit/bcf295c2d4a410b3502e3229b588af46abf121b3))


### Bug Fixes

* **ci:** check out PR head repository in Package workflow ([#88](https://github.com/aws-actions/amazon-ecs-deploy-express-service/issues/88)) ([c2f8eb5](https://github.com/aws-actions/amazon-ecs-deploy-express-service/commit/c2f8eb51855888b2e4937f3d5b4482d652aa2055))
* treat rollback statuses as terminal deployment failures ([#62](https://github.com/aws-actions/amazon-ecs-deploy-express-service/issues/62)) ([eb489b3](https://github.com/aws-actions/amazon-ecs-deploy-express-service/commit/eb489b3f09f276e215bcf0a769e3471f983723db))

### [1.2.2](https://github.com/aws-actions/amazon-ecs-deploy-express-service/compare/v1.2.1...v1.2.2) (2026-06-30)

### [1.2.1](https://github.com/aws-actions/amazon-ecs-deploy-express-service/compare/v1.2.0...v1.2.1) (2026-04-15)

## [1.2.0](https://github.com/aws-actions/amazon-ecs-deploy-express-service/compare/v1.1.0...v1.2.0) (2026-01-16)


### Features

* Add support for tagging via CreateExpressGatewayService ([#19](https://github.com/aws-actions/amazon-ecs-deploy-express-service/issues/19)) ([1432a6b](https://github.com/aws-actions/amazon-ecs-deploy-express-service/commit/1432a6b9a553bb19690b6f4e5d6001da17160ffc))
* Support tag management on update ([#20](https://github.com/aws-actions/amazon-ecs-deploy-express-service/issues/20)) ([8486d9d](https://github.com/aws-actions/amazon-ecs-deploy-express-service/commit/8486d9d7f22d8732e02a196c85669c8c05d3fca9))

## 1.1.0 (2025-12-17)


### Features

* Expanding support for Create and Describe ([aeae5d8](https://github.com/aws-actions/amazon-ecs-deploy-express-service/commit/aeae5d8159157c7d5e375ae7d51aba9318396b25))
* Require service-name as input ([#3](https://github.com/aws-actions/amazon-ecs-deploy-express-service/issues/3)) ([4fe4c1d](https://github.com/aws-actions/amazon-ecs-deploy-express-service/commit/4fe4c1d14c93216b1796662ec2613aeefa2f3226))
* Update README for v1 release ([#10](https://github.com/aws-actions/amazon-ecs-deploy-express-service/issues/10)) ([039760b](https://github.com/aws-actions/amazon-ecs-deploy-express-service/commit/039760b74105975e199a4de3e7ef8f40b1c85f9f))

## 1.0.0 (2025-12-01)


### Features

* Expanding support for Create and Describe ([aeae5d8](https://github.com/aws-actions/amazon-ecs-deploy-express-service/commit/aeae5d8159157c7d5e375ae7d51aba9318396b25))
* Require service-name as input ([#3](https://github.com/aws-actions/amazon-ecs-deploy-express-service/issues/3)) ([4fe4c1d](https://github.com/aws-actions/amazon-ecs-deploy-express-service/commit/4fe4c1d14c93216b1796662ec2613aeefa2f3226))
* Update README for v1 release ([#10](https://github.com/aws-actions/amazon-ecs-deploy-express-service/issues/10)) ([039760b](https://github.com/aws-actions/amazon-ecs-deploy-express-service/commit/039760b74105975e199a4de3e7ef8f40b1c85f9f))

## [1.0.0] - 2024-12-01

### Features

* Initial release of Amazon ECS Deploy Express Service action
* Support for creating and updating ECS Express Mode services
* Automatic infrastructure provisioning (ALB, target groups, security groups)
* Container configuration with environment variables and secrets
* Resource configuration (CPU, memory, task role)
* Network configuration (subnets, security groups)
* Health check configuration
* Auto-scaling configuration with multiple metrics
* Deployment monitoring with status tracking
* Service endpoint output

### Documentation

* Comprehensive README with usage examples
* IAM permissions documentation
* Troubleshooting guide
* Contributing guidelines
* Code of conduct

[1.0.0]: https://github.com/aws-actions/amazon-ecs-deploy-express-service/releases/tag/v1.0.0
