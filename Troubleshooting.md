# Troubleshooting

프로젝트 실행 및 CI/CD 파이프라인 운용 과정에서 자주 발생하는 에러와 해결 방법입니다.

## 주요 가이드 문서 (상호 링크)

- [시작 가이드 (Getting Started)](https://github.com/qkrdmsrj/eunseo/wiki/Getting%E2%80%90Started)
- [개발 가이드 (Development-Guide)](Development-Guide)

## 자주 묻는 오류 및 해결책

### 1. GitHub Actions 403 Permission Error
- **원인:** Workflow의 GITHUB_TOKEN 권한 부족
- **해결:** Repository `Settings` -> `Actions` -> `General` -> `Workflow permissions`에서 **`Read and write permissions`** 체크

### 2. Windows 환경 경로 인식을 위한 구분자 오류
- **원인:** 슬래시(`/`) 및 역슬래시(`\`) 혼용 문제
- **해결:** `os.path.join()` 메서드를 사용해 OS 독립적 경로 연결