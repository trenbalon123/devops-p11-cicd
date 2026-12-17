# П11 — CI/CD (GitHub Actions, Docker Hub, ArgoCD)

[![LINT-TEST-BUILD-CHECK](https://github.com/trenbalon123/devops-p11-cicd/actions/workflows/cicd.yml/badge.svg)](https://github.com/trenbalon123/devops-p11-cicd/actions/workflows/cicd.yml)

Учебный проект с полным CI/CD-циклом: проверки на ветке `dev` (`pylint`, `pytest`, тестовая сборка контейнера), сборка и публикация образа `logdog1234/devops-psu:latest` на Docker Hub при мерже в `master`, обновление манифеста в ветке `release` и автодеплой через ArgoCD в Minikube.
