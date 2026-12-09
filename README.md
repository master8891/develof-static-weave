# develof-static-weave

works.develof.com 빌드 완성본 보관소. 소스 코드 없음. 구조와 배포 방식은 develof-static 과 같음.

- `weave/<버전>/main.dart.<해시>.js`, `weave/<버전>/assets/...`
- 배포: weave_work/tools/fe_deploy.sh 가 빌드 뒤 `python publish.py weave <build/web>` 실행
- 사이트당 2버전 유지, jsDelivr 가 응답하지 않으면 사이트 서버 파일로 자동 대체
