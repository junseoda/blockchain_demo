# Security Notes

## 환경변수 원칙

프론트엔드에서 읽는 `VITE_*` 값은 브라우저에 노출됩니다. 따라서 다음 값은 절대 `VITE_`로 만들지 않습니다.

- wallet private key
- seed phrase
- provider secret
- admin account secret
- paid RPC provider secret

## 공개 가능한 값

```bash
VITE_WALLETCONNECT_PROJECT_ID=
VITE_PREDICTION_MARKET_ADDRESS=
VITE_CHAIN_ID=11155111
VITE_SEPOLIA_RPC_URL=https://rpc.sepolia.org
```

## 로컬 전용 값

```bash
SEPOLIA_RPC_URL=
PRIVATE_KEY=
```

## 저장소 정리 권장

현재 공개 저장소에는 과제/발표 자료와 외부 PDF가 포함되어 있습니다. 파일명에 이름과 학번 형태의 개인정보가 포함된 자료는 공개 포트폴리오에서 제거하거나 비공개 저장소로 분리하는 것을 권장합니다.

이미 Git history에 포함된 경우 파일 삭제만으로 과거 노출이 사라지지는 않습니다. 필요한 경우 다음 조치를 검토합니다.

- GitHub secret scanning 확인
- 노출된 key가 있었다면 key rotation
- 민감 파일 history rewrite
- 발표/과제 자료의 공개 허용 범위 재검토
