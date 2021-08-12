## 기본 구조
변조를 감지할 디렉토리/파일의 hash를 모두 구해 DB화해놓은 뒤 이후 검증

## 바이너리 사용 방법
1. DB 형성
```bash
export CHECK_FILES='/home/ubuntu/test-file,/tmp/test-tmp' # /home/ubuntu/test-file 파일과 /tmp/test-tmp 파일의 Hash를 DB에 저장 (디렉토리일 경우 하위 파일들 모두 포함)
checkfile init
```

2. 위/변조 검증
```bash
checkfile verify
```

## K8s에서의 사용 시나리오
1. 이미지 빌드
  - Case 1) CI/CD S2I 파이프라인을 통해 이미지를 빌드하는 경우 [PoC 가이드](https://github.com/tmax-cloud/catalog/tree/sh-pilot/was#%EC%8B%A0%ED%95%9C-pilot-%EC%9A%A9-%EA%B0%80%EC%9D%B4%EB%93%9C)를 참고하시면 됩니다.  
(해당 빌더 이미지들에 checkfile 바이너리가 포함돼있으며, 이미지 Build 과정 중 checkfile init을 수행함)
  - Case 2) CI/CD S2I 파이프라인을 통하지 않은 이미지 빌드의 경우 [checkfile 바이너리](https://github.com/cqbqdd11519/checkfile/releases/download/v0.0.4/checkfile)를 실행 가능하도록 해당 이미지에 포함해 빌드해야 합니다.
2. Deployment/Pod 설정
    1. 변조 감지 디렉토리 설정 (Case2의 경우만 설정)  
    컨테이너 env 설정에 CHECK_FILES 환경 변수 설정  
    ex)  
    ```yaml
         env:
         - name: CHECK_FILES
           value: /home/ubuntu/test-file,/tmp/test-tmp
    ```
    2. 컨테이너 Command 설정 (Case2의 경우만 설정)  
    checkfile init을 먼저 수행한 이후 해당 컨테이너에서 실행해야 할 커맨드 입력  
    ex)  
    ```yaml
      command:
      - /bin/sh
      - -c
      - |
        checkfile init
        <원래 컨테이너의 Command>
    ```
    3. LivenessProbe 설정  
    주기적으로 checkfile verify를 실행해 파일 위/변조 감지 ([참조](https://github.com/tmax-cloud/catalog/blob/269e7a6ea42b6ce0f92efea4d8b322ac67c9c83d/was/tomcat/tomcat-template.yaml#L135))  
    ex)
    ```yaml
              livenessProbe:
                exec:
                  command:
                  - checkfile
                  - verify
                initialDelaySeconds: 5
                periodSeconds: 5
                failureThreshold: 1
    ```
    참고) `checkfile verify -o <Logstash 주소>:<http input plugin 포트>` 실행 시 위/변조 감지 결과가 Logstash로 http post됨  
    참고) `checkfile verify -o <Logstash 주소>:<http input plugin 포트> -o <Fluentd 주소>:<http input plugin 포트>` 실행 시 위/변조 감지 결과가 Logstash와 Fluentd로 http post됨


## 참고
### 로그
로그의 경우 stdout 또는 파일로 출력하거나 Logstash로 HTTP Post할 수 있도록 개발되어 있습니다. (Default: stdout 출력)  
Logstash로의 전송을 위해서는 Logstash에 http input 플러그인 설치가 필요합니다.

로그는 json 형태이며 포맷은 다음과 같습니다.
> - isTampered (bool) : 타겟 파일 중 변조된 파일이 있는지 여부  
> - timestamp (string) : 이 로그의 타임스탬프  
> - tamperedFiles (array) : 변조된 파일 목록  
>   - filePath (string) : 변조된 파일 경로  
>   - originalHash (string) : 변조 전 해시  
>   - tamperedHash (string) : 변조 후 해시

ex)
```json
{
  "isTampered": true,
  "timestamp": "",
  "tamperedFiles": [
    {
      "filePath": "/home/sunghyun/tmp/b.json",
      "tamperedHash": "2f2e89b80f9f6e149bdcd3b75c5f3bba13f06d8d",
      "originalHash": "5f36b2ea290645ee34d943220a14b54ee5ea5be5"
    }
  ]
}
```