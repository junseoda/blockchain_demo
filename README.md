# Polymarket Lite dApp

> A React + Vite + Solidity prediction-market dApp connected to a Sepolia `PredictionMarket` smart contract.

[![Frontend](https://img.shields.io/badge/Frontend-React%20%2B%20Vite-646CFF?style=flat&logo=vite&logoColor=white)](./src)
[![Contract](https://img.shields.io/badge/Contract-Solidity-363636?style=flat&logo=solidity&logoColor=white)](./contracts/PredictionMarket.sol)
[![Network](https://img.shields.io/badge/Network-Sepolia-627EEA?style=flat&logo=ethereum&logoColor=white)](./hardhat.config.ts)
[![Deploy](https://img.shields.io/badge/Deploy-Vercel-000000?style=flat&logo=vercel&logoColor=white)](./vercel.json)

## 프로젝트 개요

`blockchain_demo`는 예측시장 dApp을 학습하고 구현한 프로젝트입니다. Sepolia testnet에 배포된 `PredictionMarket` 컨트랙트를 기준으로 시장 생성, 베팅, 결과 확정, 보상 청구 흐름을 프론트엔드에서 확인할 수 있게 구성했습니다.

채용용 포트폴리오에서는 대표 프로젝트보다는 보조 프로젝트로 보여주는 것이 적합합니다. 이유는 블록체인 컨트랙트, 지갑 연결, 프론트 상태 처리 경험을 보여줄 수 있지만, 현재 README와 저장소에는 과제/발표 파일과 생성 산출물이 함께 포함되어 있어 정리가 필요하기 때문입니다.

## 핵심 기능

| 기능 | 설명 | 관련 경로 |
| --- | --- | --- |
| 예측시장 컨트랙트 | 시장 생성, 베팅, 결과 확정, 보상 청구 | `contracts/PredictionMarket.sol` |
| 지갑 연결 | RainbowKit / wagmi 기반 지갑 연결 | `src/config/wagmi.ts`, `src/components/WalletConnectButton.tsx` |
| 시장 목록/상세 | 컨트랙트에서 시장 정보를 읽고 화면에 표시 | `src/pages/MarketsPage.tsx`, `src/pages/MarketDetailPage.tsx` |
| 베팅 UI | outcome 선택, 트랜잭션 실행, 네트워크 경고 | `src/components/BettingPanel.tsx`, `src/components/NetworkWarning.tsx` |
| 관리자 기능 | owner 계정의 시장 생성 및 결과 확정 흐름 | `src/pages/AdminPage.tsx`, `src/components/AdminPanel.tsx` |

## 기술 스택

| 영역 | 기술 |
| --- | --- |
| Frontend | React 18, Vite, TypeScript, React Router, Tailwind CSS, lucide-react |
| Web3 | wagmi, viem, RainbowKit, ethers |
| Smart Contract | Solidity 0.8.20, OpenZeppelin Ownable, ReentrancyGuard |
| Tooling | Hardhat 3, Mocha, Chai, TypeScript |
| Deployment | Vercel SPA rewrite, Sepolia testnet |

## 시스템 구조

```mermaid
flowchart LR
  User["User Wallet"] --> UI["React / Vite UI"]
  UI --> Wagmi["wagmi + viem"]
  Wagmi --> RPC["Sepolia RPC"]
  RPC --> Contract["PredictionMarket Contract"]

  Admin["Owner Wallet"] --> UI
  UI --> Env["VITE_* Runtime Config"]
```

## Smart Contract 요약

`PredictionMarket.sol`은 2개 outcome을 가진 단순 예측시장 컨트랙트입니다.

- `createMarket`: owner가 시장 생성
- `placeBet`: 사용자가 outcome A/B 중 하나에 ETH 베팅
- `resolveMarket`: owner가 winning outcome 확정
- `claimWinnings`: 승리 outcome에 베팅한 사용자가 보상 청구
- `getMarket`, `getUserBet`: 조회 함수

보상 청구는 `ReentrancyGuard`를 사용하고, 이미 청구한 사용자는 `claimed` mapping으로 중복 청구를 막습니다.

## 실행 방법

```bash
npm install
npm run compile
npm test
npm run build
```

개발 서버:

```bash
npm run dev
```

Sepolia 배포:

```bash
npm run deploy:sepolia
```

배포 후 출력되는 컨트랙트 주소를 `.env` 또는 Vercel 환경변수의 `VITE_PREDICTION_MARKET_ADDRESS`에 설정합니다.

## 환경변수

프론트엔드에 노출 가능한 값:

```bash
VITE_WALLETCONNECT_PROJECT_ID=your_walletconnect_project_id
VITE_PREDICTION_MARKET_ADDRESS=0xYourSepoliaPredictionMarketAddress
VITE_CHAIN_ID=11155111
VITE_SEPOLIA_RPC_URL=https://rpc.sepolia.org
```

컨트랙트 배포 시 로컬에서만 사용하는 값:

```bash
SEPOLIA_RPC_URL=https://sepolia.infura.io/v3/YOUR_KEY
PRIVATE_KEY=0xYourSepoliaDeploymentPrivateKey
```

`PRIVATE_KEY`, provider secret, wallet seed phrase는 절대 `VITE_` 환경변수나 Vercel 프론트 환경변수에 넣지 않습니다.

## 배포

`vercel.json`은 Vite build 결과물인 `dist`를 사용하고, SPA 라우팅을 위해 모든 경로를 `/index.html`로 rewrite합니다.

```bash
npm run build
```

## 폴더 구조

```text
blockchain_demo/
  contracts/
    PredictionMarket.sol
  scripts/
    deploy.ts
  src/
    components/
    config/
    contracts/
    pages/
    App.tsx
    main.tsx
  test/
    PredictionMarket.test.ts
  hardhat.config.ts
  package.json
  vercel.json
```

## 현재 상태와 정리 필요 항목

- dApp과 smart contract 구조는 포트폴리오 보조 프로젝트로 보여줄 수 있습니다.
- 저장소에는 Hardhat/Vite 생성 산출물, 발표/과제 파일, 외부 PDF가 함께 포함되어 있어 공개 포트폴리오 관점에서는 정리 권장입니다.
- 과제 파일명에 이름과 학번 형태의 개인정보가 포함되어 있으므로 공개 유지 여부를 확인해야 합니다.
- 실제 배포된 컨트랙트 주소와 Vercel URL은 README 상단에 추가하면 더 좋습니다. 확인 전에는 TODO로 남깁니다.

## TODO

- [ ] Live Demo URL 추가
- [ ] Sepolia 배포 컨트랙트 주소 확인 후 README에 추가
- [ ] 과제/발표 파일과 외부 PDF의 공개 필요성 검토
- [ ] 생성 산출물(`artifacts`, `cache`, `*.tsbuildinfo`) 정리 여부 결정
- [ ] contract test와 frontend build 결과를 PR에 첨부
