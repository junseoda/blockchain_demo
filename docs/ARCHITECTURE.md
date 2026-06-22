# Architecture

> Architecture notes for the Polymarket Lite dApp.

## Overview

이 프로젝트는 React/Vite 프론트엔드와 Sepolia testnet 스마트 컨트랙트를 연결한 예측시장 dApp입니다.

```mermaid
flowchart TD
  A["React UI"] --> B["wagmi / viem"]
  B --> C["Sepolia RPC"]
  C --> D["PredictionMarket.sol"]
  E["Wallet"] --> B
  F["Hardhat Deploy Script"] --> D
```

## Frontend

- `src/App.tsx`: route 정의
- `src/pages/MarketsPage.tsx`: 시장 목록
- `src/pages/MarketDetailPage.tsx`: 시장 상세와 베팅
- `src/pages/AdminPage.tsx`: 관리자 작업
- `src/components/NetworkWarning.tsx`: Sepolia 네트워크 경고
- `src/config/env.ts`: `VITE_*` 환경변수 로딩
- `src/config/wagmi.ts`: wallet/RPC configuration

## Contract

`contracts/PredictionMarket.sol`은 다음 상태를 관리합니다.

- market title, description, category, outcome A/B
- outcome별 pool
- user별 bet amount
- resolved 여부와 winning outcome
- claimed 여부

컨트랙트는 `Ownable`로 관리자 작업을 제한하고, `claimWinnings`에는 `ReentrancyGuard`를 적용합니다.

## Deployment Flow

1. `.env`에 `SEPOLIA_RPC_URL`, `PRIVATE_KEY` 설정
2. `npm run compile`
3. `npm run deploy:sepolia`
4. 출력된 contract address를 `VITE_PREDICTION_MARKET_ADDRESS`에 설정
5. `npm run build`
6. Vercel 환경변수에 공개 가능한 `VITE_*` 값만 등록

## Risk Notes

- testnet 프로젝트이므로 실제 자산을 다루는 production contract로 간주하지 않습니다.
- private key는 로컬 배포 시에만 사용하며 브라우저 환경변수로 노출하지 않습니다.
- 기존 public history에 개인 과제 파일이 포함되어 있으면 제거 후에도 history에는 남을 수 있으므로 필요 시 GitHub history rewrite를 별도로 검토해야 합니다.
