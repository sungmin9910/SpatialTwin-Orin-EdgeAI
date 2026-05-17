# 🤖 SpatialTwin-Orin-EdgeAI

> **Jetson Orin Nano 기반 실시간 YOLO11s TensorRT 객체 탐지 및 디지털 트윈 공간 매핑 백엔드 엔진**

---

## 📌 프로젝트 개요 (Overview)
본 프로젝트는 NVIDIA Jetson Orin Nano 엣지 디바이스 환경에 특화되어 구동되는 **고성능 컴퓨터 비전 및 공간 디지털 트윈 연동 시스템**입니다.  
최신 YOLO11s 객체 탐지 모델을 TensorRT로 컴파일하여 초고속 실시간 추론을 보장하며, 탐지된 공간 객체 메타데이터를 백엔드 웹 서버로 전송하여 디지털 트윈 매핑을 물리적으로 양방향 연결합니다.

---

## 🛠️ 기술 스택 (Tech Stack)
* **OS**: Linux (Ubuntu 20.04 LTS on Jetson JetPack 6.x)
* **Processor**: NVIDIA Jetson Orin Nano (8GB)
* **AI Frameworks**: 
  <img src="https://img.shields.io/badge/TensorRT-76B900?style=flat-square&logo=nvidia&logoColor=white" height="24"/> <img src="https://img.shields.io/badge/YOLO11-00599C?style=flat-square&logo=opencv&logoColor=white" height="24"/> <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" height="24"/>
* **Backend**: Python FastAPI, WebSocket

---

## 📂 폴더 구조 (Folder Structure)
* `edge_jetson/` : Jetson Orin 보드에서 직접 카메라 스트림을 받아서 YOLO11s TensorRT 엔진으로 추론하고 바운딩 박스를 렌더링하는 클라이언트 스크립트 모음.
* `backend/` : 엣지 보드로부터 수집된 실시간 감지 데이터(Object Type, 좌표, 신뢰도 등)를 받아 웹 디지털 트윈 대시보드와 WebSocket으로 실시간 스트리밍해 주는 백엔드 웹 API 서버.
* `docs/` : YOLOv11 모델의 TensorRT 변환 캘리브레이션 벤치마크 성과 지표 가이드.

---

## 🚀 구동 및 최적화 매뉴얼 (Quick Start)

### 1. YOLO11s 모델 TensorRT 엔진 변환
Jetson Orin Nano의 NVDLA 및 GPU 성능을 극대화하기 위해 PyTorch 가중치(`.pt`)를 FP16 고정 소수점 TensorRT 엔진(`.engine`)으로 컴파일합니다:
```bash
yolo export model=yolo11s.pt format=engine half=True device=0
```

### 2. 백엔드 서버 기동
```bash
cd backend
pip install -r requirements.txt
uvicorn main:app --host 0.0.0.0 --port 8000 --reload
```

### 3. Jetson Orin Edge AI 추론 실행
CSI 카메라 또는 USB 웹캠 스트림을 활성화하여 실시간 추론을 기동하고 감지된 이벤트 데이터를 백엔드로 브로드캐스트합니다:
```bash
cd edge_jetson
python run_inference.py --engine yolo11s.engine --server_url http://<BACKEND_IP>:8000
```

---

## 👨‍💻 연구원 정보
* **한성민 ( 전북대학교 농업기계공학과 / 석사과정 )**
* 📧 **Contact**: `yuyu6243@gmail.com`
