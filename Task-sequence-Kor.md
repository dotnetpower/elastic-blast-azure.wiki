Submit
1. Config 파일 적용
    - .ini 파일로 구성
    - cloud-provider, cluster, blast 섹션으로 구분
    - cloud-provider 의 설정이 azure* 로 시작하면 CSP 를 AZURE 로 판단, gcp*, aws* 도 가능
    - 읽어들인 config 를 이용하여 ElasticBlastConfig 인스턴스 생성
        - config 에 정의도니 db의 위치에 대한 metadata 를 읽을수 있는지 확인 (metadata 는 dbtype-metadata.json 또는 *js 로 저장되어 있음; prot의 경우 pjs)
        ![image](https://github.com/user-attachments/assets/3d8ff5cc-302d-47da-8b43-1d2f9bc2ad41)
        - config에 machine_type을 정의하지 않으면 metadata 기반으로 필요한 machine_type 을 판단
        - blast 의 batch length 를 설정하고 label 을 생성(Azure 에서는 REST API 가 공백을 허용하지 않으므로 json 형태로 설정 함)
2. resource quota 확인(구현 필요) - 현재 AWS 만 구현된 상태이며 GCP, AZURE 는 pass
3. 실행중인 클러스터 확인
    - K8S 가 실행중인지를 확인하는 것은 아니고 버킷/스토리지의 /resultss/metadata/disk-id.txt 파일 존재 여부 확인(GCP, AZURE 동일)
    - config 에 정의된 클러스터가 실행중이라면 `Previous instance of cluster xxx is still {status} ` 로 오류 발생 시키고 강제 종료됨.
4. metadata 를 스토리지에 기록
    - /results/metadata/elastic-blast-config.json 파일 형태로 저장 - azcopy 를 통해 sas token과 함께 파일 전송
5. query split mode 를 판단 - 예제로 사용하는 JAIJZ01 의 경우 CLIENT 로 지정됨. `CLIENT | CLOUD_ONE_STAGE | CLOUD_TWO_STAGE `
6. queries 과 query length 확인
    - FASTAReader 클래스에서 batch_len 을 기준으로 몇개로 나눌지 판단.
    - 쿼리는 `/results/query_batches/batch_000.fa`,`/results/query_batches/batch_001.fa`, `/results/query_batches/batch_002.fa` 형태
7. blast options 에서 taxnomy 핕터 설정이 된 경우 필터링 (도움 필요)
8. 지정한 위치에 blastdb 가 존재 하는지 확인, db 이름으로 포함된 파일을 찾는 구조
    - 본 예제에서는 다음과 같음.
      ![image](https://github.com/user-attachments/assets/d2088904-b125-4788-b482-35b153480706)
9. 쿼리 파일을 업로드
    - 로컬에 생성해둔 쿼리파일을 cloud 로 복사 batch_'azcopy cp /tmp/tmpni17r918/* https://<storage account>.blob.core.windows.net/results/query_batches/?<sas_token> --recursive=true'
10. query length 파일 업로드
    - /results/metadata/query_length.txt 로 length 만 기록
11. 실제 submit 작업 시작
    1. initialize cluster
        - db 확인...