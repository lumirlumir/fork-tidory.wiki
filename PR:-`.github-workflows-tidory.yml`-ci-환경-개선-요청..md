# `.github/workflows/tidory.yml` ci 환경 개선 요청.

안녕하세요! @pronist님. **tidory** 프레임워크와 **hELLO** 스킨 정말 잘 이용하고 있습니다.😊

다름이 아니라, [tidory](https://github.com/lumirlumir/tidory) 및 [hello](https://github.com/pronist/hello) 리포지토리에 존재하는 `.github/workflows/tidory.yml`을 이용한 CI 환경에 개선이 필요하여 이렇게 PR을 올리게 되었습니다.

## 1. 기존 방식의 문제점.

### 1-1. `node.js 12` 버전이 deprecated 됨에 따라 발생하는 문제.

- 아래 스크린샷과 같이, `node.js 12`버전이 deprecated 됨에 따라 `16`버전의 사용을 강제하며, `16`버전 역시 deprecated 됨에 따라 `20`버전으로 업데이트하여 사용할 것을 권하고 있습니다.

![image](https://github.com/pronist/hello/assets/119669540/dca373cd-e44f-4c4a-9757-6252ac43a546)

### 1-2. `npm run production`이 정상 작동하지 않는 문제.

- 기존에 이용하던 `node.js 12`버전이 github 정책에 의해 강제로 `16`버전으로 업데이트 됨에 따라, `npm run production`이 진행될 때 **버전 호환성** 이슈로 인해 오류가 발생합니다.

- 이는 node.js 16버전, `actions/checkout@v2` 및 `actions/setup-node@v2`, 그리고 `webpack-cli` 사이의 **버전 호환성** 이슈로 인해 발생하는 것으로 추정됩니다.

![image](https://github.com/pronist/hello/assets/119669540/93881018-b02c-471d-9f4b-85c8b13b3c22)

## 2. 문제 해결 방식

아래 방식들을 통해 문제를 해결하였으며, CI 환경의 속도 및 효율성은 올리되 기존에 작성하신 작업 흐름에는 지장이 없게 수정하였습니다.

- github `actions` 및 `node.js`의 버전을 수정하여 **버전 호환성** 문제를 해결하였습니다.
- 캐시 기능을 도입하여 CI 환경 수행 속도를 개선하였습니다.
- 기존 `npm install --no-optional` 방식 대신 `npm ci`를 채택하였습니다. 

## 3. 상세 수정 내역

상세 수정 내역은 아래와 같습니다.

### 3-1. `actions/checkout@v2` -> `actions/checkout@v4`

- `actions/checkout@v2`에서 가장 최신 버전인 `actions/checkout@v4`로 업데이트를 진행하였습니다.

### 3-2. `actions/setup-node@v2` -> `actions/setup-node@v4`

- `actions/setup-node@v2`에서 가장 최신 버전인 `actions/setup-node@v4`로 업데이트를 진행하였습니다.

### 3-3. `node-version: 12` -> `node-version: 20`

- 상단 스크린샷에서의 권장사항에 따라 `node.js 20` 버전으로의 업데이트를 진행하였습니다.

### 3-4. `cache: npm`

- `actions/setup-node@v4` 과정에서 cache 기능을 도입하여 성능을 개선하였습니다.

### 3-5. `actions/cache@v4`

```yaml
- uses: actions/cache@v4
  with:
    path: ~/.npm
    key: ${{ runner.os }}-node-${{ hashFiles('**/package-lock.json') }}
```

- 상단 코드와 같이 github `actions`에서 제공하는 cache 기능을 도입하여 성능을 개선하였습니다.

### 3-6. `npm install --no-optional` -> `npm ci`

- tidory 프레임워크에는 `--no-optional` 플래그를 사용하지 않는 것을 확인하고, 왜 hello 스킨에서만 `--no-optional`을 사용하는지 의문이 생겼습니다.
- 확인 결과, `--no-optional`을 사용하지 않고 `npm install`을 진행할 경우, 위에서 언급한 **버전 호환성** 이슈로 인해 오류가 발생하였습니다.
- 따라서, 기존의 `npm install --no-optional` 방식 대신 `npm ci` 방식을 채택하였습니다.
- CI 환경에서는 `npm install` 보다 `npm ci`를 사용할 것을 권장하는데 그 이유는 [여기](https://stackoverflow.com/questions/52499617/what-is-the-difference-between-npm-install-and-npm-ci)를 참고해주시면 감사하겠습니다.

## 4. 결과

- 호환성 문제 등 위에서 언급한 모든 문제를 해결하고, 성능은 개선하였습니다.

![image](https://github.com/pronist/hello/assets/119669540/aacf24f9-2398-45c2-8d8f-c115c7e9ad23)
![image](https://github.com/pronist/hello/assets/119669540/f30c64a2-3481-44ff-9317-d7f40132bedc)
![image](https://github.com/pronist/hello/assets/119669540/7e44a7cd-4d99-4f3d-b38c-c7a96525f6e0)
![image](https://github.com/pronist/hello/assets/119669540/7cc195da-6996-4df5-b2e1-67243ac59b2f)

## P.S

- 혹시 보충해야 할 부분이 있으면 말씀해주시면 감사하겠습니다.😊
- hello 스킨 리포지토리에 올린 내용과 동일한 내용입니다.