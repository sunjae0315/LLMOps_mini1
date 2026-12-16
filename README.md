# LLMOps_mini1
공정거래위원회 가맹정보(Neon DB·실시간 공공데이터 API)와 Claude AI를 결합한 외식 프랜차이즈 창업 의사결정 및 리스크 분석 파이프라인입니다. 18개 전용 조회·집계 툴로 업종 추천, 브랜드 비교, 투자금 시뮬레이션을 수행하고, 5종 데이터 시각화 차트가 포함된 종합 리스크 분석 A4 PDF 보고서를 자동 생성합니다.

# 외식 프랜차이즈 통합 창업 상담·리스크 분석기

Google Colab에서 외식업 업종 탐색부터 프랜차이즈 브랜드 비교, 창업 비용 시뮬레이션, 종합 리스크 보고서 및 PDF 생성까지 지원하는 대화형 분석 도구입니다.

## 목차

1. [개발 기간](#1-개발-기간)
2. [개발 환경](#2-개발-환경)
3. [주요 기능](#3-주요-기능)
4. [소스 코드](#4-소스-코드)
5. [실행 방법](#5-실행-방법)
6. [필수 설정](#6-필수-설정)
7. [데이터 출처 및 유의사항](#7-데이터-출처-및-유의사항)

## 1. 개발 기간

- 개발 기간: YYYY.MM.DD ~ YYYY.MM.DD (실제 시작일과 종료일 입력)

## 2. 개발 환경

| 구분 | 환경 |
|---|---|
| 실행 환경 | Google Colab |
| 언어 | Python (Colab 런타임 기본 버전) |
| 데이터베이스 | Neon PostgreSQL |
| 생성형 AI | Anthropic Claude API, 모델명 claude-haiku-5-5 |
| 주요 라이브러리 | SQLAlchemy, psycopg, Anthropic SDK, aiohttp, pandas, NumPy, Markdown, WeasyPrint, Matplotlib, IPython |
| 외부 API | 공정거래위원회 가맹사업 정보공개 API (API 카탈로그 CSV에 등록된 엔드포인트) |

Colab 런타임에서 필요한 패키지를 자동 설치하도록 구성되어 있습니다. PDF 렌더링을 위해 폰트와 Pango 관련 시스템 패키지도 Colab에서 설치합니다. 패키지 버전은 별도로 고정되어 있지 않아 실행 시점의 Colab 환경에 따라 달라질 수 있습니다.

## 3. 주요 기능

### 업종 탐색 및 추천

- 외식 업종을 안정성·수익성·성장성 가중치로 추천
- 업종별 주요 지표와 지역별 업종 점유 비중 조회
- 복수 업종 지표 비교
- 지원 업종: 치킨, 피자, 한식, 분식, 중식, 일식, 서양식, 패스트푸드

### 브랜드 검색 및 비교

- 키워드와 업종으로 브랜드 검색
- 점포 수, 평균 매출, 순증감, 해지율 조건으로 브랜드 필터링
- 브랜드의 연도별 점포 추이, 직영·가맹 비율, 17개 시·도별 점포 분포 조회
- 2~3개 브랜드의 매출·점포·투자비·본사 재무·법 위반·리스크 지표 비교

### 창업 비용 및 데이터 점검

- 가맹비, 교육비, 보증금, 기타 부담금과 인테리어 비용 집계
- 희망 면적과 보유 예산을 반영한 초기 투자비 시뮬레이션
- 결측 코드와 API 데이터 없음·호출 실패 상태 확인

### 리스크 분석 및 보고서

- 본사 재무, 법 위반, 점포 증감, 해지율, 매출 표본 등을 규칙 기반으로 평가
- 분석 결과를 바탕으로 Claude가 종합 리스크 보고서 작성
- PDF 보고서 생성 및 Colab 다운로드
- 보고서에는 본사 재무, 평균 매출 추이, 점포 증감, 지역 분포 등 4종의 차트를 삽입합니다.
- 종료 시 Claude 토큰 사용량과 툴 호출 통계를 출력하고 툴 사용 로그를 기록합니다.

### 코드 워크플로우
<img width="1800" height="1440" alt="workflow-overview" src="https://github.com/user-attachments/assets/92a7774f-073a-4255-9be6-b76fbaa60246" />
<img width="1800" height="1800" alt="tool-map-18" src="https://github.com/user-attachments/assets/b9a511db-4b90-400b-bb25-68cf600b0f41" />

## 4. 소스 코드

````
# 최종본 (본체 + 시각화)

# Colab에서만 시스템·Python 패키지를 자동 준비합니다.
import os, subprocess, sys
if os.path.isdir("/content"):
    subprocess.run(["bash", "-lc", "apt-get -qq update >/dev/null 2>&1 && apt-get -qq install -y fonts-liberation fonts-dejavu-core fonts-nanum fonts-noto-color-emoji libpango-1.0-0 libpangoft2-1.0-0 >/dev/null 2>&1 && fc-cache -f"], check=False)
    subprocess.run([sys.executable, "-m", "pip", "install", "-q", "psycopg[binary]", "sqlalchemy", "anthropic", "aiohttp", "pandas", "markdown", "weasyprint", "matplotlib"], check=False)

import os, re, io, time, json, base64, logging, asyncio, aiohttp, markdown
import numpy as np
import pandas as pd
import matplotlib
matplotlib.use("Agg")
import matplotlib.pyplot as plt
import matplotlib.font_manager as fm
from datetime import datetime, timezone, timedelta
from anthropic import AsyncAnthropic
from sqlalchemy import create_engine, text, bindparam
from weasyprint import HTML
from urllib.parse import unquote
from IPython.display import display, Markdown, Image
from google.colab import userdata, files

logging.getLogger("weasyprint").setLevel(logging.ERROR)

def _init_korean_font() -> None:
    nanum_path = "/usr/share/fonts/truetype/nanum/NanumGothic.ttf"
    if "NanumGothic" not in {f.name for f in fm.fontManager.ttflist} and os.path.exists(nanum_path):
        fm.fontManager.addfont(nanum_path)
    if "NanumGothic" in {f.name for f in fm.fontManager.ttflist}:
        plt.rcParams["font.family"] = "NanumGothic"
    else:
        plt.rcParams["font.family"] = "DejaVu Sans"
    plt.rcParams["axes.unicode_minus"] = False

_init_korean_font()

# ==============================================================================
# 1. 환경 설정, 상수, 단위 변환 및 툴 로깅 초기화
# ==============================================================================
def get_secret(key: str) -> str:
    val = userdata.get(key)
    if not val or not val.strip('"\' '):
        raise RuntimeError(f"Colab Secret '{key}'가 설정되지 않았습니다. 좌측 열쇠 아이콘에서 등록해 주세요.")
    return val.strip('"\' ')

engine = create_engine(get_secret("NEON_DATABASE_URL"), pool_pre_ping=True)
claude = AsyncAnthropic(api_key=get_secret("ANTHROPIC_API_MODEL2"))
DATA_GO_KR_KEY = unquote(get_secret("DATA_GO_KR_API_KEY"))
MODEL = "claude-haiku-5-5"
MAX_OUTPUT_TOKENS = 128000  # claude-haiku-5-5 최대 출력 한도 (thinking 포함)

CATALOG_CSV = "ftc_franchise_api_catalog_105_End_Point_URL.csv"
TOOL_LOG_FILE = "tool_usage_logs.jsonl"
KST = timezone(timedelta(hours=9))

EXCLUDED_INDUSTRIES = ("기타 외식", "기타 외국식", "주점", "음료", "커피", "아이스크림/빙수", "제과제빵")
INDUSTRIES = ["치킨", "피자", "한식", "분식", "중식", "일식", "서양식", "패스트푸드"]
REGIONS = ["서울", "부산", "대구", "인천", "광주", "대전", "울산", "세종", "경기", "강원", "충북", "충남", "전북", "전남", "경북", "경남", "제주"]
CAPITAL_REGIONS = {"서울", "인천", "경기"}
REGION_ALIASES = {
    "서울특별시": "서울", "서울시": "서울", "부산광역시": "부산", "부산시": "부산",
    "대구광역시": "대구", "대구시": "대구", "인천광역시": "인천", "인천시": "인천",
    "광주광역시": "광주", "광주시": "광주", "대전광역시": "대전", "대전시": "대전",
    "울산광역시": "울산", "울산시": "울산", "세종특별자치시": "세종", "세종시": "세종",
    "경기도": "경기", "강원도": "강원", "강원특별자치도": "강원",
    "충청북도": "충북", "충청남도": "충남",
    "전라북도": "전북", "전북특별자치도": "전북", "전라남도": "전남",
    "경상북도": "경북", "경상남도": "경남", "제주도": "제주", "제주특별자치도": "제주",
}
PRIORITY = {"균형": (0.4, 0.3, 0.3), "안정": (0.6, 0.2, 0.2), "수익": (0.2, 0.6, 0.2), "성장": (0.2, 0.2, 0.6)}

# 컬럼정의서(SNAKE_CASE / camelCase) + 기존 DB·API 필드 통합 매핑
FIELD_KOR_MAP = {
    "ALS_JNGHQ_MNG_NO": "가명가맹본부관리번호", "alsJnghqMngNo": "가명가맹본부관리번호", "jnghdqrtrsMnno": "가맹본부관리번호",
    "ALS_BRAND_MNG_NO": "가명브랜드관리번호", "alsBrandMngNo": "가명브랜드관리번호", "brandMnno": "브랜드관리번호",
    "JNG_BIZ_CRTR_YR": "가맹사업기준연도", "jngBizCrtrYr": "가맹사업기준연도", "jngBizCrtraYr": "가맹사업기준연도", "yr": "기준연도",
    "FYR": "회계연도", "fyr": "회계연도", "acntgYr": "회계연도", "PRVYR_FYR": "이전연도회계연도", "prvyrFyr": "이전연도회계연도",
    "JNGHQ_RGN_NM": "가맹본부지역명", "jnghqRgnNm": "가맹본부지역명", "areaNm": "지역",
    "JNG_BIZ_STRT_YMD": "가맹사업개시일자", "jngBizStrtYmd": "가맹사업개시일자", "jngBizStrtDate": "가맹사업개시일",
    "brandNm": "브랜드명", "corpNm": "법인명", "jnghdqrtrsConmNm": "가맹본부상호", "entScaleNm": "기업규모",
    "indutyLclasNm": "업종대분류", "indutyMlsfcNm": "업종중분류", "TPBIZ_MCLSF_NM": "업종중분류명", "tpbizMclsfNm": "업종중분류명",
    "majrGdsNm": "주요취급품목",
    "FRCS_CNT": "가맹점수", "frcsCnt": "가맹점수", "DMS_CNT": "직영점수", "dmsCnt": "직영점수",
    "PRVYR_FRCS_CNT": "이전연도가맹점수", "prvyrFrcsCnt": "이전연도가맹점수",
    "PRVYR_DMS_CNT": "이전연도직영점수", "prvyrDmsCnt": "이전연도직영점수",
    "allFrcsDmsCnt": "전체점포수", "wholFrcsCnt": "업종전체가맹점수",
    "newFrcsRgsCnt": "신규개점수", "ctrtEndCnt": "계약종료수", "ctrtCncltnCnt": "계약해지수", "nmChgCnt": "명의변경수",
    "newFrcsRt": "신규개점률(%)", "endCncltnRt": "종료해지율(%)", "bfyrVersusEndCncltnDiffRt": "전년대비폐점증감률(%)",
    "corecActnCnt": "시정조치수(건)", "cvlLwsuitFailCnt": "민사소송패소수(건)", "pnshSnCnt": "형벌선고수(건)",
    "FRST_CTRT_YYCNT": "최초계약년수(년)", "frstCtrtYycnt": "최초계약년수(년)", "frstCtrtYrCnt": "최초계약기간(년)",
    "PRLG_CTRT_YYCNT": "연장계약년수(년)", "prlgCtrtYycnt": "연장계약년수(년)", "extnCtrtYrCnt": "연장계약기간(년)",
    "PRVYR_FRST_CTRT_YYCNT": "이전연도최초계약년수(년)", "prvyrFrstCtrtYycnt": "이전연도최초계약년수(년)",
    "PRVYR_PRLG_CTRT_YYCNT": "이전연도연장계약년수(년)", "prvyrPrlgCtrtYycnt": "이전연도연장계약년수(년)",
    "rcmdEmpCnt": "권장종업원수(명)",
    "STOR_CRTR_AREA": "점포기준면적(㎡)", "storCrtrArea": "점포기준면적(㎡)", "storCrtraAr": "점포기준면적(㎡)",
    "PRVYR_STOR_CRTR_AREA": "이전연도점포기준면적(㎡)", "prvyrStorCrtrArea": "이전연도점포기준면적(㎡)",
    "JNG_BZMN_JNG_AMT": "가맹사업자가맹금액(천원)", "jngBzmnJngAmt": "가맹사업자가맹금액(천원)", "jngAmt": "가맹비(천원)",
    "JNG_BZMN_EDU_AMT": "가맹사업자교육금액(천원)", "jngBzmnEduAmt": "가맹사업자교육금액(천원)", "edctnAmt": "교육비(천원)",
    "JNG_BZMN_GRNTE_AMT": "가맹사업자보증금액(천원)", "jngBzmnGrnteAmt": "가맹사업자보증금액(천원)",
    "JNG_BZMN_ETC_AMT": "가맹사업자기타금액(천원)", "jngBzmnEtcAmt": "가맹사업자기타금액(천원)", "etcAmt": "기타비용(천원)",
    "DEPST_AMT": "예치금액(천원)", "depstAmt": "예치금액(천원)", "dpstAmt": "보증금(천원)", "smtnAmt": "합계금액(천원)",
    "UNIT_AREA_INTRR_AMT": "단위면적인테리어금액(천원)", "unitAreaIntrrAmt": "단위면적인테리어금액(천원)",
    "unitArIntrrAmtScopeVal": "단위면적인테리어금액(천원)",
    "INTRR_AMT": "인테리어금액(천원)", "intrrAmt": "인테리어금액(천원)", "intrrAmtScopeVal": "총 인테리어비용(천원)",
    "PRVYR_JNG_BZMN_JNG_AMT": "이전연도가맹사업자가맹금액(천원)", "prvyrJngBzmnJngAmt": "이전연도가맹사업자가맹금액(천원)",
    "PRVYR_JNG_BZMN_EDU_AMT": "이전연도가맹사업자교육금액(천원)", "prvyrJngBzmnEduAmt": "이전연도가맹사업자교육금액(천원)",
    "PRVYR_JNG_BZMN_GRNTE_AMT": "이전연도가맹사업자보증금액(천원)", "prvyrJngBzmnGrnteAmt": "이전연도가맹사업자보증금액(천원)",
    "PRVYR_JNG_BZMN_ETC_AMT": "이전연도가맹사업자기타금액(천원)", "prvyrJngBzmnEtcAmt": "이전연도가맹사업자기타금액(천원)",
    "PRVYR_DEPST_AMT": "이전연도예치금액(천원)", "prvyrDepstAmt": "이전연도예치금액(천원)",
    "PRVYR_UNIT_AREA_INTRR_AMT": "이전연도단위면적인테리어금액(천원)", "prvyrUnitAreaIntrrAmt": "이전연도단위면적인테리어금액(천원)",
    "PRVYR_INTRR_AMT": "이전연도인테리어금액(천원)", "prvyrIntrrAmt": "이전연도인테리어금액(천원)",
    "assetsAmtScopeVal": "자산총액(천원)", "caplAmtScopeVal": "자본총액(천원)", "debtAmtScopeVal": "부채총액(천원)",
    "slsAmtScopeVal": "본사매출액(천원)", "bsnProfitAmtScopeVal": "본사영업이익(천원)", "thstrmNtpfAmtScopeVal": "당기순이익(천원)",
    "AVG_SLS_AMT": "평균매출금액(천원)", "avgSlsAmt": "평균매출금액(천원)", "avrgSlsAmt": "가맹점평균매출액(천원)",
    "fyerAvrgSlsAmtScopeVal": "연평균매출액(천원)",
    "AREA_UNIT_AVG_SLS_AMT": "면적단위평균매출금액(천원)", "areaUnitAvgSlsAmt": "면적단위평균매출금액(천원)",
    "arUnitAvrgSlsAmt": "면적당평균매출액(천원)", "arFyerAvrgSlsAmtScopeVal": "단위면적당연평균매출액(천원)",
    "PRVYR_AVG_SLS_AMT": "이전연도평균매출금액(천원)", "prvyrAvgSlsAmt": "이전연도평균매출금액(천원)",
    "PRVYR_AREA_UNIT_AVG_SLS_AMT": "이전연도면적단위평균매출금액(천원)", "prvyrAreaUnitAvgSlsAmt": "이전연도면적단위평균매출금액(천원)",
}

INSPECTION_CODE_MAP = {
    "A01": "정상결측: 직전연도 브랜드 자료 없음",
    "A02": "정상결측: 평균매출 미공개(가맹점수 5개 이하)",
    "A03": "정상결측: 평균매출 미공개(최초사업연도)",
    "A04": "정상결측: 직전연도 평균매출 정상결측(가맹점수 5개 이하) 등",
    "M01": "확인대상: 가맹사업개시일자 원천 미기재",
    "M02": "확인대상: 평균매출 결측(업무규칙으로 설명되지 않음)",
    "M03": "확인대상: 인테리어 현재연도 값 결측",
    "M04": "확인대상: 직전연도 원천값 결측",
    "M05": "확인대상: 전년도 값 결합 누락 의심 등",
    "M06": "확인대상: 면적단위평균매출금액 원천 미기재",
    "M07": "확인대상: 당해년도 부담금정보 결측",
}

_AMT_KEY_RE = re.compile(r'(?:_?amt|amtscopeval|_?cst|_?fee)$', re.I)
_AREA_KEY_RE = re.compile(r'(?:_?area|crtraar|crtrar|storar)$', re.I)

API_SEMAPHORE = asyncio.Semaphore(10)
API_TIMEOUT = aiohttp.ClientTimeout(total=12)
usage = {"calls": 0, "input": 0, "output": 0, "cost_usd": 0.0}
tool_logs: list[dict] = []
_API_CACHE: dict[tuple[str, str, str], dict] = {}
_API_CACHE_PENDING: dict[tuple[str, str, str], asyncio.Task] = {}
_REPORT_RUNNING = False

def record_usage(res_usage) -> None:
    in_tok = getattr(res_usage, "input_tokens", 0) or 0
    out_tok = getattr(res_usage, "output_tokens", 0) or 0
    usage["calls"] += 1
    usage["input"] += in_tok
    usage["output"] += out_tok
    in_rate, out_rate = (0.50, 2.50) if in_tok > 100_000 else (0.10, 0.50)
    usage["cost_usd"] += (in_tok * in_rate + out_tok * out_rate) / 1_000_000

async def call_claude(**kwargs):
    kwargs.setdefault("model", MODEL)
    kwargs.setdefault("max_tokens", MAX_OUTPUT_TOKENS)
    async with claude.messages.stream(**kwargs) as stream:
        return await stream.get_final_message()

def append_tool_log(entry: dict) -> None:
    tool_logs.append(entry)
    try:
        with open(TOOL_LOG_FILE, "a", encoding="utf-8") as fp:
            fp.write(json.dumps(entry, ensure_ascii=False, default=str) + "\n")
    except Exception:
        pass

def q_all(sql: str, expanding_keys: tuple[str, ...] = (), **params) -> list[dict]:
    stmt = text(sql)
    if expanding_keys:
        stmt = stmt.bindparams(*(bindparam(k, expanding=True) for k in expanding_keys))
    with engine.connect() as conn:
        return [dict(r) for r in conn.execute(stmt, params).mappings().all()]

def normalize_region(region: str | None) -> str | None:
    if not region:
        return None
    r = region.strip()
    if r in REGIONS:
        return r
    if r in REGION_ALIASES:
        return REGION_ALIASES[r]
    return next((reg for reg in REGIONS if reg in r), None)

def _norm_corp_name(name: str | None) -> str:
    if not name:
        return ""
    return re.sub(r'(?:주식회사|\(주\)|㈜|유한회사|\(유\)|\s+)', '', str(name)).strip().lower()

def _fmt_num_krw(n: float) -> str:
    if abs(n) >= 100_000:
        txt = f"{n / 100_000:,.2f}".rstrip("0").rstrip(".")
        return f"{txt}억원"
    txt = f"{n / 10:,.1f}".rstrip("0").rstrip(".")
    return f"{txt}만원"

def _fmt_krw_short(n: float) -> str:
    if abs(n) >= 100_000:
        txt = f"{n / 100_000:,.2f}".rstrip("0").rstrip(".")
        return f"{txt}억"
    txt = f"{n / 10:,.1f}".rstrip("0").rstrip(".")
    return f"{txt}만"

def _parse_range(val) -> tuple[float, float] | None:
    if val is None or isinstance(val, bool):
        return None
    s = str(val).strip()
    if not s or s.upper() in ("NAN", "NONE", "-") or s.upper() in INSPECTION_CODE_MAP:
        return None
    if "~" in s:
        parts = [p.strip().replace(",", "") for p in s.split("~") if p.strip()]
        if len(parts) == 2:
            try:
                a, b = float(parts[0]), float(parts[1])
                return (min(a, b), max(a, b))
            except ValueError:
                return None
    m_rng = re.fullmatch(r'\s*(-?[\d,]+(?:\.\d+)?)\s*-\s*(-?[\d,]+(?:\.\d+)?)\s*', s)
    if m_rng:
        a, b = float(m_rng.group(1).replace(",", "")), float(m_rng.group(2).replace(",", ""))
        return (min(a, b), max(a, b))
    s_clean = s.replace(",", "")
    if re.fullmatch(r'-?\d+(?:\.\d+)?', s_clean):
        v = float(s_clean)
        return (v, v)
    return None

def _parse_localized_range(val) -> tuple[float, float] | None:
    if val is None or isinstance(val, bool):
        return None
    s = str(val).strip()
    if not s or re.match(r'^[AM]\d{2}\b', s.upper()):
        return None
    s_raw = re.sub(r'\s*\([^()]*\)\s*$', '', s).strip()
    return _parse_range(s_raw)

def _to_num(val) -> float | None:
    r = _parse_localized_range(val)
    return (r[0] + r[1]) / 2.0 if r else None

def _fmt_range_krw(r: tuple[float, float] | None) -> str | None:
    if r is None:
        return None
    return _fmt_num_krw(r[0]) if abs(r[0] - r[1]) < 1e-6 else f"{_fmt_num_krw(r[0])}~{_fmt_num_krw(r[1])}"

def format_thousand_won(val) -> str | object:
    if val is None or isinstance(val, bool):
        return val
    s = str(val).strip()
    if not s or s in ("-", "nan", "None"):
        return val
    r = _parse_range(s)
    if r is not None:
        return f"{s} ({_fmt_range_krw(r)})"
    return val

def format_area_sqm(val) -> str | object:
    if val is None or isinstance(val, bool):
        return val
    s = str(val).strip()
    if not s or s in ("-", "nan", "None") or s.endswith("㎡"):
        return val
    if re.fullmatch(r'[\d,]+(?:\.\d+)?(?:\s*[~\-]\s*[\d,]+(?:\.\d+)?)?', s):
        return f"{s}㎡"
    return val

def localize_records(records: list[dict]) -> list[dict]:
    out = []
    for row in records:
        mapped = {}
        for k, v in row.items():
            kor_k = FIELD_KOR_MAP.get(k) or FIELD_KOR_MAP.get(k.upper()) or k
            v_str = str(v).strip().upper() if v is not None else ""
            if v_str in INSPECTION_CODE_MAP:
                mapped[kor_k] = f"{v_str} ({INSPECTION_CODE_MAP[v_str]})"
            elif kor_k.endswith("(천원)") or _AMT_KEY_RE.search(k):
                out_k = kor_k if kor_k.endswith("(천원)") else f"{kor_k}(천원)"
                mapped[out_k] = format_thousand_won(v)
            elif kor_k.endswith("(㎡)") or _AREA_KEY_RE.search(k):
                out_k = kor_k if kor_k.endswith("(㎡)") else f"{kor_k}(㎡)"
                mapped[out_k] = format_area_sqm(v)
            else:
                mapped[kor_k] = v
        out.append(mapped)
    return out

# ==============================================================================
# 2. 카탈로그 CSV 로드 및 마크다운·PDF 서식 보정 헬퍼
# ==============================================================================
def load_active_apis(csv_path: str = CATALOG_CSV) -> list[dict]:
    if not os.path.exists(csv_path):
        print(f"📂 '{csv_path}' 파일이 없어 업로드 창을 엽니다.")
        uploaded = files.upload()
        if csv_path not in uploaded:
            raise FileNotFoundError(f"반드시 '{csv_path}' 파일을 업로드해 주세요.")
    df = pd.read_csv(csv_path)
    op_col = "sevice endpoint" if "sevice endpoint" in df.columns else "get"
    valid = df[df["Endpoint"].astype(str).str.strip().str.startswith("http") & df[op_col].notna()]
    apis = []
    for _, r in valid.iterrows():
        ep = str(r["Endpoint"]).strip()
        op = str(r[op_col]).strip()
        name = str(r["서비스명"]).strip()
        ep_low, op_low = ep.lower(), op.lower()
        if "jnghdqrtrs" in ep_low or "jnghdqrtr" in ep_low or "가맹본부" in name:
            ptype = "hq"
        elif "stats" in ep_low or "stats" in op_low or "통계" in name:
            ptype = "yr_stats"
        else:
            ptype = "brand"
        apis.append({
            "no": str(r["번호"]).strip(),
            "name": name,
            "url": f"{ep.rstrip('/')}/{op.lstrip('/')}",
            "ptype": ptype,
        })
    return apis

ACTIVE_APIS = load_active_apis()

def clean_md(md_text: str) -> str:
    md_text = re.sub(r'[\uff01-\uff5e]', lambda m: chr(ord(m.group(0)) - 0xFEE0), md_text)
    md_text = re.sub(r'\*\*(`[^`]+`)\*\*', r'\1', md_text)
    md_text = re.sub(r'(^[^\n|][^\n]*)\n(\s*\|[^\n]+\|)', r'\1\n\n\2', md_text, flags=re.M)
    md_text = re.sub(r'(^\s*\|[^\n]+\|)\n([^\n|\s][^\n]*)', r'\1\n\n\2', md_text, flags=re.M)
    md_text = re.sub(
        r'^(>[^\n]*?[^-/>\s])\s+(\*\*(?:브랜드명|가맹본부|기준연도|단위 표기)\*\*\s*:)',
        r'\1  \n> \2',
        md_text,
        flags=re.M,
    )
    md_text = re.sub(r'(^>[^\n]*?[^\s])\n(>\s*\*\*[^*]+\*\*\s*:)', r'\1  \n\2', md_text, flags=re.M)
    return re.sub(r'^(\s*(?:[-*]|\d+\.)\s+)\[\s*\]', r'\1☐', md_text, flags=re.M)

def save_pdf(md_text: str, brand_name: str, charts: dict[str, dict] | None = None) -> str:
    safe_name = re.sub(r'[\\/*?:"<>|]', '_', brand_name).strip() or "brand"
    pdf_file = f"{safe_name}_리스크분석보고서.pdf"
    html_body = markdown.markdown(clean_md(md_text), extensions=["tables", "fenced_code"])
    html_body = re.sub(
        r'(<h3\b[^>]*>.*?)(?=<h[123]\b|\Z)',
        lambda m: f'<div class="subsec">{m.group(1)}</div>' if len(m.group(1)) < 3000 else m.group(1),
        html_body,
        flags=re.S,
    )
    html_body = re.sub(r'<p>(<strong>[^<]+</strong>)</p>', r'<p class="keep-next">\1</p>', html_body)

    if charts:
        def _repl_chart(match):
            key = match.group(1).strip()
            ch = charts.get(key)
            if not ch:
                return ""
            cap = f'<div class="chart-caption">{ch["caption"]}</div>' if ch.get("caption") else ""
            return f'<div class="chart-block"><img src="data:image/png;base64,{ch["b64"]}" alt="{ch["title"]}"/>{cap}</div>'

        html_body = re.sub(
            r'(?:<p>\s*)?\[\[CHART:([^\]]+)\]\](?:\s*</p>)?',
            _repl_chart,
            html_body,
        )

    html = f"""<!DOCTYPE html><html lang="ko"><head><meta charset="UTF-8"><style>
        @page {{ size: A4; margin: 18mm 15mm; }}
        @font-face {{
            font-family: 'EmojiFallback';
            src: local('Noto Color Emoji');
            unicode-range: U+1F300-1FAFF, U+2600-260F, U+2611-27BF;
        }}
        body {{
            font-family: 'Liberation Sans', 'DejaVu Sans', 'NanumGothic', 'EmojiFallback', sans-serif;
            font-size: 10pt; line-height: 1.65; color: #1f2937;
            font-variant-numeric: proportional-nums;
            letter-spacing: normal;
        }}
        h1, h2, h3 {{ break-after: avoid; page-break-after: avoid; break-inside: avoid; page-break-inside: avoid; }}
        h1 {{ font-size: 18pt; color: #0f294a; border-bottom: 2.5px solid #1e40af; padding-bottom: 8px; }}
        h2 {{ font-size: 13pt; color: #1e3a8a; border-bottom: 1.5px solid #93c5fd; padding-bottom: 4px; margin-top: 20px; }}
        h3 {{ font-size: 11pt; color: #1d4ed8; margin-top: 14px; }}
        .subsec {{ break-inside: avoid; page-break-inside: avoid; }}
        .keep-next {{ break-after: avoid; page-break-after: avoid; }}
        .chart-block {{
            margin: 12px 0 16px 0; padding: 10px 12px;
            border: 1px solid #dbeafe; border-radius: 6px; background: #ffffff;
            break-inside: avoid; page-break-inside: avoid;
        }}
        .chart-block img {{ display: block; width: 100%; max-width: 100%; height: auto; margin: 0 auto; }}
        .chart-caption {{ font-size: 8.5pt; color: #475569; margin-top: 6px; text-align: center; }}
        blockquote {{ background: #f0f7ff; border-left: 4px solid #2563eb; border-radius: 0 6px 6px 0; padding: 12px 16px; margin: 12px 0; font-size: 9.5pt; break-inside: avoid; page-break-inside: avoid; }}
        blockquote p, blockquote ul {{ margin: 0; list-style: none; padding-left: 0; }}
        table {{ width: 100%; border-collapse: collapse; margin: 12px 0; font-size: 9pt; page-break-inside: auto; }}
        tr {{ page-break-inside: avoid; }}
        th, td {{ border: 1px solid #cbd5e1; padding: 7px 9px; text-align: left; }}
        th {{ background: #eff6ff; color: #1e3a8a; white-space: nowrap; }}
        td:first-child {{ min-width: 95px; }}
        tr:nth-child(even) td {{ background: #f8fafc; }}
    </style></head><body>{html_body}</body></html>"""
    HTML(string=html).write_pdf(pdf_file)
    return pdf_file

# ==============================================================================
# 3. 내부 DB · API 공용 조회 헬퍼 (캐시 포함)
# ==============================================================================
_TABLE_MAP = {}

def get_industry_tables() -> dict:
    if _TABLE_MAP:
        return _TABLE_MAP
    need = {
        "ov": {"droperStorCnt", "brandAvrgBsnPdVal", "rgsRtrcnFrcsRt"},
        "fin": {"avgSalsPrfRt", "lbltRt", "tpbizMclsfNm"},
        "cls": {"endCncltnRt", "newFrcsRt", "tpbizMclsfNm"},
        "reg": {"areaNm", "frcsRate", "indutyMlsfcNm", "jngBizCrtraYr"},
    }
    cols = {}
    rows = q_all(
        "SELECT table_schema, table_name, column_name "
        "FROM information_schema.columns "
        "WHERE table_schema NOT IN ('pg_catalog', 'information_schema') "
        "ORDER BY table_schema, table_name"
    )
    for r in rows:
        cols.setdefault((r["table_schema"], r["table_name"]), set()).add(r["column_name"])

    resolved = {}
    for k, req in need.items():
        matches = [st for st, cs in cols.items() if req <= cs]
        if not matches:
            raise RuntimeError(f"필수 컬럼 {sorted(req)}을(를) 가진 '{k}' 테이블을 DB에서 찾을 수 없습니다.")
        clean_matches = [st for st in matches if not re.search(r'(bak|backup|tmp|old|test)', st[1], re.I)]
        s, t = (clean_matches or matches)[0]
        resolved[k] = f'"{s}"."{t}"'
    _TABLE_MAP.update(resolved)
    return _TABLE_MAP

def _prank_expr(col: str, desc: bool = False) -> str:
    order = f"{col} DESC" if desc else f"{col} ASC"
    return f"CASE WHEN {col} IS NULL THEN 0.0 ELSE PERCENT_RANK() OVER (PARTITION BY ({col} IS NOT NULL) ORDER BY {order}) END"

def query_industries(region: str | None = None, priority: str = "균형") -> list[dict]:
    t = get_industry_tables()
    w_s, w_p, w_g = PRIORITY.get(priority, PRIORITY["균형"])
    sql = f"""
    WITH y AS (SELECT MAX("yr"::int) AS yr FROM {t['ov']} WHERE "indutyLclasNm" = '외식'),
    b AS (
        SELECT "indutyMlsfcNm" AS industry, "frcsCnt"::numeric AS frcs_cnt, "frcsIncRt"::numeric AS frcs_inc_rt,
               "newFrcsRt"::numeric AS new_frcs_rt, "rgsRtrcnFrcsRt"::numeric AS cancel_rt, "brandCnt"::numeric AS brand_cnt,
               COALESCE(NULLIF(substring("brandAvrgBsnPdVal" from '(\\d+)년'), '')::int, 0)*12
               + COALESCE(NULLIF(substring("brandAvrgBsnPdVal" from '(\\d+)개월'), '')::int, 0) AS brand_age_months
        FROM {t['ov']} WHERE "yr"::int = (SELECT yr FROM y) AND "indutyLclasNm" = '외식'
    ),
    f AS (
        SELECT "tpbizMclsfNm" AS industry, "avgSalsPrfRt"::numeric AS op_margin, "lbltRt"::numeric AS debt_rt
        FROM {t['fin']} WHERE "jngBizCrtrYr"::int = (SELECT yr FROM y) AND "tpbizLclsfNm" = '외식'
    ),
    c AS (
        SELECT "tpbizMclsfNm" AS industry, "endCncltnRt"::numeric AS end_rt
        FROM {t['cls']} WHERE "jngBizCrtrYr"::int = (SELECT yr FROM y) AND "tpbizLclsfNm" = '외식'
    ),
    n AS (
        SELECT "indutyMlsfcNm" AS industry, SUM("frcsCnt"::numeric) AS nation_frcs,
               SUM("frcsCnt"::numeric) FILTER (WHERE "areaNm" = :reg) AS region_frcs
        FROM {t['reg']} WHERE "jngBizCrtraYr"::int = (SELECT yr FROM y) AND "indutyLclasNm" = '외식'
        GROUP BY "indutyMlsfcNm"
    ),
    m AS (
        SELECT b.*, f.op_margin, f.debt_rt, c.end_rt, n.nation_frcs, n.region_frcs
        FROM b LEFT JOIN f USING (industry) LEFT JOIN c USING (industry) LEFT JOIN n USING (industry)
        WHERE b.industry NOT IN :excluded
    ),
    sc AS (
        SELECT m.*,
               {_prank_expr('cancel_rt', desc=True)} r1,
               {_prank_expr('debt_rt', desc=True)} r2,
               {_prank_expr('brand_age_months', desc=False)} r3,
               {_prank_expr('op_margin', desc=False)} r4,
               {_prank_expr('frcs_inc_rt', desc=False)} r5,
               {_prank_expr('new_frcs_rt', desc=False)} r6
        FROM m
    ),
    s2 AS (
        SELECT sc.*, 100*(0.4*r1 + 0.3*r2 + 0.3*r3) AS stab_score,
               100*r4 AS profit_score, 100*(0.5*r5 + 0.5*r6) AS growth_score
        FROM sc
    ),
    s3 AS (
        SELECT s2.*, ({w_s}*stab_score + {w_p}*profit_score + {w_g}*growth_score) AS total_score
        FROM s2
    )
    SELECT industry, (SELECT yr FROM y) AS base_year, RANK() OVER (ORDER BY total_score DESC) AS rank_no,
           ROUND(total_score::numeric,1) total_score, ROUND(stab_score::numeric,1) stab_score,
           ROUND(profit_score::numeric,1) profit_score, ROUND(growth_score::numeric,1) growth_score,
           frcs_cnt, frcs_inc_rt, new_frcs_rt, cancel_rt, end_rt, brand_cnt, brand_age_months,
           op_margin, debt_rt, region_frcs, nation_frcs,
           ROUND(region_frcs/NULLIF(SUM(region_frcs) OVER(),0)*100,1) region_mix_pct,
           ROUND(nation_frcs/NULLIF(SUM(nation_frcs) OVER(),0)*100,1) nation_mix_pct,
           ROUND(AVG(cancel_rt) OVER(),2) avg_cancel_rt, ROUND(AVG(op_margin) OVER(),2) avg_op_margin,
           ROUND(AVG(debt_rt) OVER(),2) avg_debt_rt, ROUND(AVG(frcs_inc_rt) OVER(),2) avg_frcs_inc_rt,
           ROUND(AVG(new_frcs_rt) OVER(),2) avg_new_frcs_rt, ROUND(AVG(brand_age_months) OVER(),1) avg_brand_age_months
    FROM s3 ORDER BY rank_no, industry
    """
    return q_all(sql, expanding_keys=("excluded",), reg=region, excluded=list(EXCLUDED_INDUSTRIES))

def _resolve_brand_master(brand_name: str, allow_excluded: bool = False) -> tuple[dict | None, dict | None]:
    key = str(brand_name or "").strip()
    if not key:
        return None, {"오류": "브랜드명을 입력해 주세요."}
    esc = key.replace("\\", "\\\\").replace("%", "\\%").replace("_", "\\_")
    rows = q_all(
        'SELECT "jngBizCrtraYr","brandMnno","jnghdqrtrsMnno","brandNm","corpNm","indutyLclasNm","indutyMlsfcNm","majrGdsNm","jngBizStrtDate" '
        'FROM "브랜드 모음"."[11]브랜드 목록 정보[KEY]" '
        'WHERE "brandNm" ILIKE :pat ESCAPE \'\\\' '
        'ORDER BY (LOWER("brandNm") = LOWER(:exact)) DESC, ("brandNm" ILIKE :prefix ESCAPE \'\\\') DESC, LENGTH("brandNm") ASC, "jngBizCrtraYr" DESC LIMIT 1',
        pat=f"%{esc}%", exact=key, prefix=f"{esc}%"
    )
    if not rows:
        return None, {"오류": f"DB에서 '{key}' 브랜드를 찾을 수 없습니다."}
    m = rows[0]
    ind = str(m.get("indutyMlsfcNm") or "")
    if not allow_excluded and any(ex in ind for ex in EXCLUDED_INDUSTRIES):
        return None, {"오류": f"'{m['brandNm']}'은(는) 분석 제외 업종({ind})입니다."}
    return m, None

_OK_CODES = {"00", "0", "03", "NODATA_ERROR", "INFO-000", "NORMAL_SERVICE", "NORMAL SERVICE."}

def _parse_api_payload(raw_text: str) -> tuple[list[dict] | None, int, str | None, dict]:
    stripped = raw_text.lstrip()
    if stripped.startswith("<"):
        m_msg = re.search(r'<returnAuthMsg>(.*?)</returnAuthMsg>|<errMsg>(.*?)</errMsg>|<resultMsg>(.*?)</resultMsg>', raw_text)
        m_code = re.search(r'<returnReasonCode>(.*?)</returnReasonCode>|<resultCode>(.*?)</resultCode>', raw_text)
        msg = next((g for g in (m_msg.groups() if m_msg else ()) if g), "XML 응답 반환")
        code = next((g for g in (m_code.groups() if m_code else ()) if g), "XML")
        return None, 0, f"API XML 오류({code}: {msg})", {"raw_preview": stripped[:180]}

    payload = json.loads(raw_text)
    if not isinstance(payload, dict):
        return (payload if isinstance(payload, list) else []), 0, None, {"type": type(payload).__name__}

    resp = payload.get("response") if isinstance(payload.get("response"), dict) else {}
    body = resp.get("body") if isinstance(resp.get("body"), dict) else (
        payload.get("body") if isinstance(payload.get("body"), dict) else {}
    )
    header = resp.get("header") if isinstance(resp.get("header"), dict) else (
        payload.get("header") if isinstance(payload.get("header"), dict) else payload
    )

    rc = header.get("resultCode") if header.get("resultCode") is not None else payload.get("resultCode")
    rm = header.get("resultMsg") or payload.get("resultMsg") or ""
    if rc is not None and str(rc).strip() not in _OK_CODES:
        return None, 0, f"API 코드 오류({rc}: {rm})", {"keys": list(payload.keys()), "resultCode": rc, "resultMsg": rm}

    total_cnt = int((body.get("totalCount") if body else None) or payload.get("totalCount") or 0)
    items = body.get("items") if body and "items" in body else (payload.get("items") or payload.get("data") or [])
    if isinstance(items, dict):
        items = items.get("item", [])
    if isinstance(items, dict):
        items = [items]
    items_list = items if isinstance(items, list) else []
    meta = {"keys": list(payload.keys()), "resultCode": rc, "resultMsg": rm, "totalCount": total_cnt, "len": len(items_list)}
    return items_list, total_cnt, None, meta

async def _fetch_once(session: aiohttp.ClientSession, url: str, params: dict) -> tuple[list[dict] | None, int, str | None, dict]:
    async with session.get(url, params=params, timeout=API_TIMEOUT) as resp:
        raw_text = await resp.text()
        if resp.status != 200:
            return None, 0, f"HTTP 오류({resp.status})", {"status": resp.status, "preview": raw_text[:150]}
        return _parse_api_payload(raw_text)

async def call_api(
    session: aiohttp.ClientSession,
    api: dict,
    b_mnno: str,
    hq_mnno: str,
    bname: str,
    induty_name: str,
    yr: str,
):
    label = f"[{api['no']}번] {api['name']}"
    years_to_try = [yr]
    if yr.isdigit():
        years_to_try.append(str(int(yr) - 1))

    last_meta = {}
    async with API_SEMAPHORE:
        try:
            for try_yr in years_to_try:
                if api["ptype"] == "yr_stats":
                    collected = []
                    bname_nospace = bname.replace(" ", "")
                    for page in range(1, 11):
                        params = {"serviceKey": DATA_GO_KR_KEY, "pageNo": page, "numOfRows": 1000, "resultType": "json", "yr": try_yr}
                        items, total_cnt, err, meta = await _fetch_once(session, api["url"], params)
                        last_meta = {**meta, "yr": try_yr, "ptype": api["ptype"]}
                        if err:
                            return label, err, last_meta
                        if not items:
                            break
                        collected.extend(items)
                        if any("brandNm" in r for r in items if isinstance(r, dict)):
                            exact_hits = [r for r in collected if str(r.get("brandNm", "")).replace(" ", "") == bname_nospace]
                            if exact_hits:
                                out_lbl = f"{label} ({try_yr}년)" if try_yr != yr else label
                                return out_lbl, exact_hits, last_meta
                        if len(collected) >= total_cnt or len(items) < 1000:
                            break

                    if collected:
                        if any("brandNm" in r for r in collected if isinstance(r, dict)):
                            hits = [r for r in collected if bname in str(r.get("brandNm", ""))]
                        elif any("indutyMlsfcNm" in r or "tpbizMclsfNm" in r for r in collected if isinstance(r, dict)):
                            hits = [r for r in collected if induty_name in str(r.get("indutyMlsfcNm") or r.get("tpbizMclsfNm") or "")]
                        else:
                            hits = collected[:50]
                        if hits:
                            out_lbl = f"{label} ({try_yr}년)" if try_yr != yr else label
                            return out_lbl, hits, last_meta
                    continue

                id_key = "jnghdqrtrsMnno" if api["ptype"] == "hq" else "brandMnno"
                id_val = hq_mnno if api["ptype"] == "hq" else b_mnno
                for yr_key in ("jngBizCrtraYr", "jngBizCrtrYr"):
                    params = {
                        "serviceKey": DATA_GO_KR_KEY, "pageNo": 1, "numOfRows": 10, "resultType": "json",
                        yr_key: try_yr, id_key: id_val,
                    }
                    items, _, err, meta = await _fetch_once(session, api["url"], params)
                    last_meta = {**meta, "yr": try_yr, "yr_key": yr_key, "id_key": id_key, "ptype": api["ptype"]}
                    if err:
                        if yr_key == "jngBizCrtraYr":
                            continue
                        return label, err, last_meta
                    if items:
                        out_lbl = f"{label} ({try_yr}년)" if try_yr != yr else label
                        return out_lbl, items, last_meta
                    break

            return label, "해당 기준연도 API 데이터 없음(0건)", last_meta
        except Exception as e:
            return label, f"API 호출 예외: {e}", last_meta

async def _fetch_brand_apis(m: dict) -> dict:
    b_mnno = str(m["brandMnno"]); hq_mnno = str(m["jnghdqrtrsMnno"]); yr = str(m["jngBizCrtraYr"])
    exact_name = m["brandNm"]; induty_mid = str(m.get("indutyMlsfcNm") or "")
    async with aiohttp.ClientSession() as session:
        raw_results = await asyncio.gather(*[call_api(session, a, b_mnno, hq_mnno, exact_name, induty_mid, yr) for a in ACTIVE_APIS])
    raw_valid, loc_valid, empty_apis, error_apis, diag_samples = {}, {}, [], [], []
    for k, v, meta in raw_results:
        if isinstance(v, list):
            raw_valid[k] = v; loc_valid[k] = localize_records(v)
        elif "0건" in str(v):
            empty_apis.append(k)
            if len(diag_samples) < 2: diag_samples.append((k, meta))
        else: error_apis.append(f"{k}: {v}")
    return {"raw_valid": raw_valid, "loc_valid": loc_valid, "empty_apis": empty_apis, "error_apis": error_apis, "diag_samples": diag_samples}

async def _get_brand_apis_cached(m: dict) -> dict:
    b_mnno = str(m["brandMnno"]); hq_mnno = str(m["jnghdqrtrsMnno"]); yr = str(m["jngBizCrtraYr"])
    ckey = (b_mnno, hq_mnno, yr)
    if ckey in _API_CACHE: return _API_CACHE[ckey]
    pending = _API_CACHE_PENDING.get(ckey)
    if pending is None:
        pending = asyncio.create_task(_fetch_brand_apis(m)); _API_CACHE_PENDING[ckey] = pending
    try:
        bundle = await pending; _API_CACHE[ckey] = bundle; return bundle
    finally:
        if _API_CACHE_PENDING.get(ckey) is pending: _API_CACHE_PENDING.pop(ckey, None)

def _first_field_val(rows_list: list[dict], keys: tuple[str, ...]):
    for r in rows_list:
        for k in keys:
            if k not in r or r[k] in (None, "", "-", "NaN", "nan"):
                continue
            if str(r[k]).strip().upper() in INSPECTION_CODE_MAP:
                continue
            return r[k]
    return None

def _filter_api_bucket(bundle: dict, label_pat: str, key_set: set[str]):
    raw_hits, loc_hits = {}, {}
    for lbl, rows in bundle["raw_valid"].items():
        if re.search(label_pat, lbl) or any(k in row for row in rows for k in key_set):
            raw_hits[lbl] = rows
            loc_hits[lbl] = bundle["loc_valid"][lbl]
    return raw_hits, loc_hits

# ==============================================================================
# 4. 18개 경량 조회·집계·시뮬레이션·리포트 툴 구현 + 통합 실행 로거
# ==============================================================================
async def tool_recommend_industries(args: dict) -> dict:
    raw_region = args.get("region")
    norm_region = normalize_region(raw_region)
    if raw_region and not norm_region:
        return {"오류": f"지원하지 않는 지역명('{raw_region}')입니다. 가능 지역: {', '.join(REGIONS)}"}
    priority = args.get("priority", "균형")
    if priority not in PRIORITY:
        priority = "균형"
    rows = query_industries(norm_region, priority)
    top_n = max(1, min(int(args.get("top_n") or 3), len(rows) or 3))
    return {"기준": {"priority": priority, "region": norm_region, "top_n": top_n}, "추천": rows[:top_n]}

async def tool_get_industry_detail(args: dict) -> dict:
    raw_region = args.get("region")
    norm_region = normalize_region(raw_region)
    if raw_region and not norm_region:
        return {"오류": f"지원하지 않는 지역명('{raw_region}')입니다."}
    ind = str(args.get("industry", "")).strip()
    if any(ex in ind for ex in EXCLUDED_INDUSTRIES):
        return {"오류": f"'{ind}'은(는) 분석 제외 업종입니다."}
    rows = query_industries(norm_region, "균형")
    hit = [r for r in rows if r["industry"] == ind]
    return {"비교대상업종수": len(rows), "조회지역": norm_region, "업종": hit[0]} if hit else {"오류": f"'{ind}' 자료 없음"}

async def tool_compare_industries(args: dict) -> dict:
    inds = [str(x).strip() for x in (args.get("industries") or []) if str(x).strip()]
    if len(inds) < 2:
        return {"오류": "비교할 업종을 2개 이상 지정해 주세요."}
    excluded_hit = [i for i in inds if any(ex in i for ex in EXCLUDED_INDUSTRIES)]
    if excluded_hit:
        return {"오류": f"분석 제외 업종 포함: {', '.join(excluded_hit)}"}
    norm_region = normalize_region(args.get("region"))
    all_rows = {r["industry"]: r for r in query_industries(norm_region, "균형")}
    picked = [all_rows[i] for i in inds if i in all_rows]
    if len(picked) < 2:
        return {"오류": f"비교 가능한 유효 업종이 부족합니다. 가능 업종: {', '.join(INDUSTRIES)}"}
    summary = {
        "종합점수_최고": max(picked, key=lambda r: float(r["total_score"] or 0))["industry"],
        "영업이익률_최고": max(picked, key=lambda r: float(r["op_margin"] or -999))["industry"],
        "해지율_최저(안정)": min(picked, key=lambda r: float(r["cancel_rt"] or 999))["industry"],
        "부채비율_최저": min(picked, key=lambda r: float(r["debt_rt"] or 9999))["industry"],
        "가맹점증가율_최고": max(picked, key=lambda r: float(r["frcs_inc_rt"] or -999))["industry"],
    }
    return {"조회지역": norm_region, "비교업종": picked, "우위항목_요약": summary}

async def tool_get_region_industry_share(args: dict) -> dict:
    raw_region = args.get("region")
    norm_region = normalize_region(raw_region)
    if not norm_region:
        return {"오류": f"지역명을 인식할 수 없습니다('{raw_region}'). 가능 지역: {', '.join(REGIONS)}"}
    rows = query_industries(norm_region, "균형")
    items = []
    for r in rows:
        reg_pct = float(r["region_mix_pct"] or 0)
        nat_pct = float(r["nation_mix_pct"] or 0)
        items.append({
            "업종": r["industry"],
            "기준연도": r["base_year"],
            "지역가맹점수": r["region_frcs"],
            "지역내비중(%)": reg_pct,
            "전국평균비중(%)": nat_pct,
            "전국대비비중차이(%p)": round(reg_pct - nat_pct, 1),
        })
    items.sort(key=lambda x: float(x["지역가맹점수"] or 0), reverse=True)
    return {"조회지역": norm_region, "총지역가맹점수": sum(float(x["지역가맹점수"] or 0) for x in items), "업종별분포": items}

async def tool_search_brands(args: dict) -> dict:
    kw = str(args.get("keyword", "")).strip()
    ind = str(args.get("industry", "") or "").strip()
    limit = max(1, min(int(args.get("limit") or 10), 20))
    if not kw and not ind:
        return {"오류": "검색 키워드 또는 업종을 입력해 주세요."}
    esc = kw.replace("\\", "\\\\").replace("%", "\\%").replace("_", "\\_")
    ind_esc = ind.replace("\\", "\\\\").replace("%", "\\%").replace("_", "\\_")
    conds = []
    params = {"lim": limit}
    if kw:
        conds.append('("brandNm" ILIKE :pat ESCAPE \'\\\' OR "corpNm" ILIKE :pat ESCAPE \'\\\')')
        params["pat"] = f"%{esc}%"
        params["exact"] = kw
        params["prefix"] = f"{esc}%"
    if ind:
        conds.append('"indutyMlsfcNm" ILIKE :ind ESCAPE \'\\\'')
        params["ind"] = f"%{ind_esc}%"

    order_expr = (
        '("brandNm" ILIKE :exact) DESC, ("brandNm" ILIKE :prefix ESCAPE \'\\\') DESC, LENGTH("brandNm") ASC, "jngBizCrtraYr" DESC'
        if kw else '"jngBizCrtraYr" DESC, "brandNm" ASC'
    )
    sql = f"""
    WITH latest AS (
        SELECT DISTINCT ON ("brandMnno")
               "jngBizCrtraYr","brandMnno","jnghdqrtrsMnno","brandNm","corpNm","indutyLclasNm","indutyMlsfcNm","majrGdsNm"
        FROM "브랜드 모음"."[11]브랜드 목록 정보[KEY]"
        WHERE {' AND '.join(conds)}
        ORDER BY "brandMnno", "jngBizCrtraYr" DESC
    )
    SELECT * FROM latest ORDER BY {order_expr} LIMIT :lim
    """
    rows = q_all(sql, **params)
    for r in rows:
        r["분석제외업종여부"] = any(ex in str(r.get("indutyMlsfcNm") or "") for ex in EXCLUDED_INDUSTRIES)
    return {"검색건수": len(rows), "후보목록": localize_records(rows)}

async def tool_filter_brands_in_industry(args: dict) -> dict:
    ind = str(args.get("industry", "")).strip()
    if any(ex in ind for ex in EXCLUDED_INDUSTRIES):
        return {"오류": f"'{ind}'은(는) 분석 제외 업종입니다."}
    if ind not in INDUSTRIES:
        return {"오류": f"지원 외식 업종만 조회 가능합니다: {', '.join(INDUSTRIES)}"}
    min_stores = int(args.get("min_stores") or 0)
    max_stores = int(args["max_stores"]) if args.get("max_stores") is not None else None
    sort_by = args.get("sort_by", "가맹점수")
    limit = max(1, min(int(args.get("limit") or 10), 20))

    sql = """
    WITH m AS (
        SELECT DISTINCT ON ("brandMnno") "brandMnno","jnghdqrtrsMnno","brandNm","corpNm","indutyMlsfcNm","jngBizCrtraYr"
        FROM "브랜드 모음"."[11]브랜드 목록 정보[KEY]"
        WHERE "indutyMlsfcNm" = :ind
        ORDER BY "brandMnno", "jngBizCrtraYr" DESC
    ),
    s AS (
        SELECT DISTINCT ON ("brandNm") "brandNm","yr","frcsCnt","newFrcsRgsCnt","ctrtEndCnt","ctrtCncltnCnt","avrgSlsAmt"
        FROM "브랜드 모음"."[32]브랜드별 가맹점 현황"
        ORDER BY "brandNm", "yr" DESC
    ),
    t3 AS (
        SELECT DISTINCT ON ("brandMnno") "brandMnno","frcsCnt" AS frcs3,"dmsCnt"
        FROM "브랜드 모음"."[3]브랜드명 가맹,직영점수 정보 NaN포함"
        WHERE ("areaNm" = '전체' OR "areaNm" IS NULL)
        ORDER BY "brandMnno", "jngBizCrtraYr" DESC
    )
    SELECT m."brandNm", m."corpNm", m."jngBizCrtraYr", s."yr" AS stats_yr,
           COALESCE(s."frcsCnt", t3.frcs3) AS raw_frcs, t3."dmsCnt",
           s."newFrcsRgsCnt", s."ctrtEndCnt", s."ctrtCncltnCnt", s."avrgSlsAmt"
    FROM m LEFT JOIN s USING ("brandNm") LEFT JOIN t3 USING ("brandMnno")
    """
    rows = q_all(sql, ind=ind)
    items = []
    for r in rows:
        frcs = _to_num(r.get("raw_frcs"))
        if frcs is None or frcs < min_stores:
            continue
        if max_stores is not None and frcs > max_stores:
            continue
        dms = _to_num(r.get("dmsCnt")) or 0
        new_c = _to_num(r.get("newFrcsRgsCnt")) or 0
        end_c = _to_num(r.get("ctrtEndCnt")) or 0
        can_c = _to_num(r.get("ctrtCncltnCnt")) or 0
        net_chg = int(round(new_c - end_c - can_c))
        close_rt = round((end_c + can_c) / frcs * 100, 2) if frcs > 0 else None
        avg_sales_rng = _parse_range(r.get("avrgSlsAmt"))
        avg_sales_mid = _to_num(r.get("avrgSlsAmt"))
        items.append({
            "브랜드명": r["brandNm"],
            "법인명": r["corpNm"],
            "기준연도": r.get("stats_yr") or r.get("jngBizCrtraYr"),
            "가맹점수": int(round(frcs)),
            "직영점수": int(round(dms)),
            "최근연도순증감": net_chg,
            "해지종료율(%)": close_rt,
            "가맹점평균매출": _fmt_range_krw(avg_sales_rng) if avg_sales_rng else "미공시",
            "_sales_sort": avg_sales_mid if avg_sales_mid is not None else -1,
        })

    if sort_by == "평균매출":
        items.sort(key=lambda x: (x["_sales_sort"], x["가맹점수"]), reverse=True)
    elif sort_by == "순증감":
        items.sort(key=lambda x: (x["최근연도순증감"], x["가맹점수"]), reverse=True)
    elif sort_by == "해지율낮은순":
        items.sort(key=lambda x: (x["해지종료율(%)"] if x["해지종료율(%)"] is not None else 999, -x["가맹점수"]))
    else:
        items.sort(key=lambda x: x["가맹점수"], reverse=True)

    result = [{k: v for k, v in it.items() if k != "_sales_sort"} for it in items[:limit]]
    return {"업종": ind, "필터조건": {"min_stores": min_stores, "max_stores": max_stores, "sort_by": sort_by}, "매칭브랜드수": len(items), "상위목록": result}

async def tool_get_brand_overview(args: dict) -> dict:
    m, err = _resolve_brand_master(args.get("brand_name", ""))
    if err:
        return err
    b_mnno, exact_name = str(m["brandMnno"]), m["brandNm"]
    trends = q_all(
        'SELECT "yr","frcsCnt","newFrcsRgsCnt","ctrtEndCnt","ctrtCncltnCnt","nmChgCnt","avrgSlsAmt","arUnitAvrgSlsAmt" '
        'FROM "브랜드 모음"."[32]브랜드별 가맹점 현황" WHERE "brandNm"=:b ORDER BY "yr" DESC LIMIT 5',
        b=exact_name
    )
    dvf = q_all(
        'SELECT "jngBizCrtraYr","areaNm","frcsCnt","dmsCnt","allFrcsDmsCnt" '
        'FROM "브랜드 모음"."[3]브랜드명 가맹,직영점수 정보 NaN포함" WHERE "brandMnno"=:b AND ("areaNm"=\'전체\' OR "areaNm" IS NULL) ORDER BY "jngBizCrtraYr" DESC LIMIT 3',
        b=b_mnno
    )

    calc = {}
    start_raw = re.sub(r'\D', '', str(m.get("jngBizStrtDate") or ""))
    if len(start_raw) >= 4:
        calc["가맹사업운영연수_추정"] = max(0, datetime.now(KST).year - int(start_raw[:4]))
    if dvf:
        f_cnt = _to_num(dvf[0].get("frcsCnt")) or 0
        d_cnt = _to_num(dvf[0].get("dmsCnt")) or 0
        tot = f_cnt + d_cnt
        calc["최신_직영점비중(%)"] = round(d_cnt / tot * 100, 2) if tot > 0 else None
    if trends:
        latest = trends[0]
        f0 = _to_num(latest.get("frcsCnt"))
        new0 = _to_num(latest.get("newFrcsRgsCnt")) or 0
        end0 = _to_num(latest.get("ctrtEndCnt")) or 0
        can0 = _to_num(latest.get("ctrtCncltnCnt")) or 0
        nm0 = _to_num(latest.get("nmChgCnt")) or 0
        calc["최신연도_순증감"] = int(round(new0 - (end0 + can0)))
        calc["최신연도_해지종료율(%)"] = round((end0 + can0) / f0 * 100, 2) if f0 and f0 > 0 else None
        calc["최신연도_신규개점률(%)"] = round(new0 / f0 * 100, 2) if f0 and f0 > 0 else None
        calc["최신연도_명의변경률(%)"] = round(nm0 / f0 * 100, 2) if f0 and f0 > 0 else None
        if len(trends) >= 2:
            f_old = _to_num(trends[-1].get("frcsCnt"))
            if f0 is not None and f_old and f_old > 0:
                calc[f"기간증감률({trends[-1]['yr']}~{latest['yr']},%)"] = round((f0 - f_old) / f_old * 100, 1)

    return {
        "브랜드마스터": localize_records([m])[0],
        "직영가맹현황": localize_records(dvf),
        "연도별점포추이": localize_records(trends),
        "집계요약": calc,
    }

async def tool_get_brand_regional_distribution(args: dict) -> dict:
    m, err = _resolve_brand_master(args.get("brand_name", ""))
    if err:
        return err
    b_mnno, exact_name = str(m["brandMnno"]), m["brandNm"]
    rows = q_all(
        'WITH latest AS ('
        '  SELECT MAX("jngBizCrtraYr") AS yr FROM "브랜드 모음"."[3]브랜드명 가맹,직영점수 정보 NaN포함" WHERE "brandMnno"=:b'
        ') '
        'SELECT "jngBizCrtraYr","areaNm","frcsCnt","dmsCnt","allFrcsDmsCnt" '
        'FROM "브랜드 모음"."[3]브랜드명 가맹,직영점수 정보 NaN포함" '
        'WHERE "brandMnno"=:b AND "jngBizCrtraYr"=(SELECT yr FROM latest) '
        '  AND "areaNm" IS NOT NULL AND "areaNm" <> \'전체\'',
        b=b_mnno
    )
    if not rows:
        return {"브랜드명": exact_name, "안내": "지역별 점포 분포 데이터가 DB에 없습니다."}

    tot_rows = q_all(
        'SELECT "frcsCnt","dmsCnt","allFrcsDmsCnt" '
        'FROM "브랜드 모음"."[3]브랜드명 가맹,직영점수 정보 NaN포함" '
        'WHERE "brandMnno"=:b AND "jngBizCrtraYr"=:yr AND "areaNm"=\'전체\' LIMIT 1',
        b=b_mnno, yr=rows[0]["jngBizCrtraYr"]
    )
    official_tot = None
    if tot_rows:
        tr = tot_rows[0]
        official_tot = int(round(_to_num(tr.get("allFrcsDmsCnt")) or ((_to_num(tr.get("frcsCnt")) or 0) + (_to_num(tr.get("dmsCnt")) or 0))))

    dist = []
    tot_all, cap_all = 0, 0
    for r in rows:
        f_cnt = int(round(_to_num(r.get("frcsCnt")) or 0))
        d_cnt = int(round(_to_num(r.get("dmsCnt")) or 0))
        s_cnt = int(round(_to_num(r.get("allFrcsDmsCnt")) or (f_cnt + d_cnt)))
        area = str(r["areaNm"]).strip()
        tot_all += s_cnt
        if area in CAPITAL_REGIONS:
            cap_all += s_cnt
        dist.append({"지역": area, "가맹점수": f_cnt, "직영점수": d_cnt, "합계점포수": s_cnt})

    for d in dist:
        d["비중(%)"] = round(d["합계점포수"] / tot_all * 100, 1) if tot_all > 0 else 0.0
    dist.sort(key=lambda x: x["합계점포수"], reverse=True)
    return {
        "브랜드명": exact_name,
        "기준연도": rows[0]["jngBizCrtraYr"],
        "총점포수_지역합산": tot_all,
        "공시_전체점포수": official_tot,
        "지역합계_일치여부": (tot_all == official_tot) if official_tot is not None else None,
        "수도권비중(%)": round(cap_all / tot_all * 100, 1) if tot_all > 0 else 0.0,
        "지역별분포": dist,
    }

async def tool_get_hq_financials(args: dict) -> dict:
    hq_mnno = str(args.get("hq_mnno") or "").strip()
    brand_name = str(args.get("brand_name") or "").strip()
    exact_name = brand_name
    target_corp = ""
    if not hq_mnno:
        m, err = _resolve_brand_master(brand_name)
        if err:
            return err
        hq_mnno = str(m["jnghdqrtrsMnno"])
        exact_name = m["brandNm"]
        target_corp = str(m.get("corpNm") or "").strip()
    elif brand_name:
        m, _ = _resolve_brand_master(brand_name)
        if m:
            exact_name = m["brandNm"]
            target_corp = str(m.get("corpNm") or "").strip()

    all_rows = q_all(
        'SELECT "jngBizCrtraYr","acntgYr","jnghdqrtrsConmNm","entScaleNm","assetsAmtScopeVal","caplAmtScopeVal","debtAmtScopeVal","slsAmtScopeVal","bsnProfitAmtScopeVal","thstrmNtpfAmtScopeVal" '
        'FROM "가맹 관련"."[5+7]가맹본부_통합정보(상세+재무)" WHERE "jnghdqrtrsMnno"=:hq ORDER BY "jngBizCrtraYr" DESC,"acntgYr" DESC LIMIT 10',
        hq=hq_mnno
    )
    if not all_rows:
        return {"브랜드명": exact_name, "가맹본부관리번호": hq_mnno, "안내": "본사 재무 데이터가 DB에 없습니다."}

    target_norm = _norm_corp_name(target_corp)
    excluded_corps = []
    excluded_cnt = 0
    if target_norm:
        rows = []
        for r in all_rows:
            row_corp = str(r.get("jnghdqrtrsConmNm") or "").strip()
            if row_corp and _norm_corp_name(row_corp) != target_norm:
                excluded_cnt += 1
                if row_corp not in excluded_corps:
                    excluded_corps.append(row_corp)
            else:
                rows.append(r)
        rows = rows[:3]
    else:
        rows = all_rows[:3]

    if not rows:
        return {
            "브랜드명": exact_name,
            "가맹본부관리번호": hq_mnno,
            "대상법인명": target_corp,
            "법인명불일치_제외건수": excluded_cnt,
            "법인명불일치_제외목록": excluded_corps,
            "재무내역": [],
            "안내": f"조회된 재무 행({excluded_cnt}건)이 모두 법인명 불일치({', '.join(excluded_corps)})로 제외되었습니다.",
        }

    latest = rows[0]
    capl_r = _parse_range(latest.get("caplAmtScopeVal"))
    debt_r = _parse_range(latest.get("debtAmtScopeVal"))
    sls_r = _parse_range(latest.get("slsAmtScopeVal"))
    op_r = _parse_range(latest.get("bsnProfitAmtScopeVal"))
    ni_r = _parse_range(latest.get("thstrmNtpfAmtScopeVal"))

    ratios = {"최신회계연도": latest.get("acntgYr")}
    ratios["재무지표_확인여부"] = {"자본총액": capl_r is not None, "영업이익": op_r is not None, "당기순이익": ni_r is not None}
    ratios["재무데이터_판정가능"] = bool(capl_r is not None and op_r is not None and ni_r is not None)
    ratios["자본잠식여부"] = (capl_r[1] <= 0) if capl_r is not None else None
    ratios["영업적자여부"] = (op_r[1] < 0) if op_r is not None else None
    ratios["당기순손실여부"] = (ni_r[1] < 0) if ni_r is not None else None
    if capl_r and debt_r and capl_r[0] > 0:
        vals = [d / c * 100 for d in debt_r for c in capl_r]
        ratios["부채비율_추정(%)"] = f"{min(vals):.1f}~{max(vals):.1f}%" if abs(min(vals) - max(vals)) > 0.1 else f"{min(vals):.1f}%"
    if sls_r and op_r and sls_r[0] > 0:
        vals = [p / s * 100 for p in op_r for s in sls_r]
        ratios["본사영업이익률_추정(%)"] = f"{min(vals):.1f}~{max(vals):.1f}%" if abs(min(vals) - max(vals)) > 0.1 else f"{min(vals):.1f}%"

    return {
        "브랜드명": exact_name,
        "가맹본부관리번호": hq_mnno,
        "대상법인명": target_corp or latest.get("jnghdqrtrsConmNm"),
        "법인명불일치_제외건수": excluded_cnt,
        "법인명불일치_제외목록": excluded_corps,
        "재무내역": localize_records(rows),
        "재무진단요약": ratios,
    }

async def tool_get_brand_sales_vs_industry(args: dict) -> dict:
    m, err = _resolve_brand_master(args.get("brand_name", ""))
    if err:
        return err
    b_mnno, exact_name, induty_mid = str(m["brandMnno"]), m["brandNm"], str(m.get("indutyMlsfcNm") or "")
    ind_esc = induty_mid.replace("\\", "\\\\").replace("%", "\\%").replace("_", "\\_")

    brand_sales = q_all(
        'SELECT "jngBizCrtraYr","acntgYr","areaNm","frcsCnt","fyerAvrgSlsAmtScopeVal","arFyerAvrgSlsAmtScopeVal" '
        'FROM "브랜드 모음"."[6]브랜드 가맹점 단위면적당 평균 매출액_추가" WHERE "brandMnno"=:b AND ("areaNm"=\'전체\' OR "areaNm" IS NULL) ORDER BY "jngBizCrtraYr" DESC LIMIT 3',
        b=b_mnno
    )
    trends = q_all(
        'SELECT "yr","frcsCnt","avrgSlsAmt","arUnitAvrgSlsAmt" FROM "브랜드 모음"."[32]브랜드별 가맹점 현황" WHERE "brandNm"=:b ORDER BY "yr" DESC LIMIT 5',
        b=exact_name
    )
    bench = q_all(
        'SELECT "jngBizCrtrYr","tpbizMclsfNm","wholFrcsCnt","frcsCnt","newFrcsRt","endCncltnRt","bfyrVersusEndCncltnDiffRt" '
        'FROM "업종관련"."[101]업종별 가치평가 재무지표 통계정보" WHERE "tpbizMclsfNm" ILIKE :m ESCAPE \'\\\' '
        'ORDER BY ("tpbizMclsfNm" = :exact) DESC, "jngBizCrtrYr" DESC LIMIT 2',
        m=f"%{ind_esc}%", exact=induty_mid
    )

    summary = {"업종": induty_mid}
    if trends:
        s_vals = [(_to_num(r.get("avrgSlsAmt")), r["yr"]) for r in trends if _to_num(r.get("avrgSlsAmt")) is not None]
        if len(s_vals) >= 2 and s_vals[-1][0] > 0:
            summary[f"평균매출증감률({s_vals[-1][1]}~{s_vals[0][1]},%)"] = round((s_vals[0][0] - s_vals[-1][0]) / s_vals[-1][0] * 100, 1)
    if brand_sales and trends:
        sample_cnt = _to_num(brand_sales[0].get("frcsCnt"))
        total_cnt = _to_num(trends[0].get("frcsCnt"))
        if sample_cnt is not None and total_cnt and total_cnt > 0:
            ratio = round(sample_cnt / total_cnt * 100, 1)
            summary["매출표본비율"] = f"{int(sample_cnt)}개 / 전체 {int(total_cnt)}개 ({ratio}%)"
            summary["표본과소주의"] = sample_cnt <= 10 or ratio < 15.0

    return {
        "브랜드명": exact_name,
        "가맹점매출_세부": localize_records(brand_sales),
        "연도별평균매출추이": localize_records(trends),
        "업종벤치마크": localize_records(bench),
        "비교요약": summary,
    }

_COST_KEYS = {
    "jngAmt", "edctnAmt", "dpstAmt", "etcAmt", "smtnAmt", "unitArIntrrAmtScopeVal", "intrrAmtScopeVal", "storCrtraAr",
    "JNG_BZMN_JNG_AMT", "jngBzmnJngAmt", "JNG_BZMN_EDU_AMT", "jngBzmnEduAmt", "JNG_BZMN_GRNTE_AMT", "jngBzmnGrnteAmt",
    "JNG_BZMN_ETC_AMT", "jngBzmnEtcAmt", "DEPST_AMT", "depstAmt", "UNIT_AREA_INTRR_AMT", "unitAreaIntrrAmt",
    "INTRR_AMT", "intrrAmt", "STOR_CRTR_AREA", "storCrtrArea",
}
_CONTRACT_KEYS = {"frstCtrtYrCnt", "extnCtrtYrCnt", "rcmdEmpCnt", "FRST_CTRT_YYCNT", "frstCtrtYycnt", "PRLG_CTRT_YYCNT", "prlgCtrtYycnt"}
_LEGAL_KEYS = {"corecActnCnt", "cvlLwsuitFailCnt", "pnshSnCnt"}

def _compute_cost_summary(raw_rows: list[dict]) -> dict:
    jng = _parse_range(_first_field_val(raw_rows, ("jngAmt", "jngBzmnJngAmt", "JNG_BZMN_JNG_AMT")))
    edu = _parse_range(_first_field_val(raw_rows, ("edctnAmt", "jngBzmnEduAmt", "JNG_BZMN_EDU_AMT")))
    dpst = _parse_range(_first_field_val(raw_rows, ("dpstAmt", "depstAmt", "DEPST_AMT", "jngBzmnGrnteAmt", "JNG_BZMN_GRNTE_AMT")))
    etc = _parse_range(_first_field_val(raw_rows, ("etcAmt", "jngBzmnEtcAmt", "JNG_BZMN_ETC_AMT")))
    smtn = _parse_range(_first_field_val(raw_rows, ("smtnAmt",)))
    unit_intrr = _parse_range(_first_field_val(raw_rows, ("unitArIntrrAmtScopeVal", "unitAreaIntrrAmt", "UNIT_AREA_INTRR_AMT")))
    tot_intrr = _parse_range(_first_field_val(raw_rows, ("intrrAmtScopeVal", "intrrAmt", "INTRR_AMT")))
    area = _parse_range(_first_field_val(raw_rows, ("storCrtraAr", "storCrtrArea", "STOR_CRTR_AREA")))

    fee_parts = [x for x in (jng, edu, dpst, etc) if x is not None]
    calc_fee_sum = (sum(p[0] for p in fee_parts), sum(p[1] for p in fee_parts)) if fee_parts else None
    fee_sum = smtn or calc_fee_sum
    total_with_intrr = (fee_sum[0] + tot_intrr[0], fee_sum[1] + tot_intrr[1]) if (fee_sum and tot_intrr) else None

    return {
        "_raw": {"jng": jng, "edu": edu, "dpst": dpst, "etc": etc, "fee_sum": fee_sum, "unit_intrr": unit_intrr, "tot_intrr": tot_intrr, "area": area, "total_with_intrr": total_with_intrr},
        "가맹비": _fmt_range_krw(jng) or "미공시",
        "교육비": _fmt_range_krw(edu) or "미공시",
        "보증금_예치금": _fmt_range_krw(dpst) or "미공시",
        "기타비용": _fmt_range_krw(etc) or "미공시",
        "초기부담금합계(인테리어제외)": _fmt_range_krw(fee_sum) or "미공시",
        "점포기준면적(㎡)": (f"{area[0]:g}㎡" if area and area[0] == area[1] else (f"{area[0]:g}~{area[1]:g}㎡" if area else "미공시")),
        "단위면적인테리어비용": _fmt_range_krw(unit_intrr) or "미공시",
        "총인테리어비용": _fmt_range_krw(tot_intrr) or "미공시",
        "초기투자총액추정(부담금+인테리어)": _fmt_range_krw(total_with_intrr) or "미공시",
    }

async def tool_get_startup_costs(args: dict) -> dict:
    m, err = _resolve_brand_master(args.get("brand_name", ""))
    if err:
        return err
    bundle = await _get_brand_apis_cached(m)
    raw_hits, loc_hits = _filter_api_bucket(bundle, r'(부담|가맹금|교육|인테리어|비용|예치|보증|투자)', _COST_KEYS)
    all_raw_rows = [r for rows in raw_hits.values() for r in rows]
    summary = _compute_cost_summary(all_raw_rows)
    summary.pop("_raw", None)
    return {"브랜드명": m["brandNm"], "비용집계요약": summary, "API원천데이터": loc_hits}

async def tool_get_contract_and_territory(args: dict) -> dict:
    m, err = _resolve_brand_master(args.get("brand_name", ""))
    if err:
        return err
    bundle = await _get_brand_apis_cached(m)
    _, loc_hits = _filter_api_bucket(bundle, r'(계약|영업지역|상권|운영|임직원|일반|개요)', _CONTRACT_KEYS)
    return {"브랜드명": m["brandNm"], "계약_상권_운영정보": loc_hits if loc_hits else "공시 데이터 미제공"}

async def tool_get_legal_risk_history(args: dict) -> dict:
    m, err = _resolve_brand_master(args.get("brand_name", ""))
    if err:
        return err
    bundle = await _get_brand_apis_cached(m)
    raw_hits, loc_hits = _filter_api_bucket(bundle, r'(시정|법위반|법 위반|소송|형벌|과태료|제재|분쟁)', _LEGAL_KEYS)
    all_rows = [r for rows in raw_hits.values() for r in rows]
    c_cnt = int(sum((_to_num(r.get("corecActnCnt")) or 0) for r in all_rows))
    l_cnt = int(sum((_to_num(r.get("cvlLwsuitFailCnt")) or 0) for r in all_rows))
    p_cnt = int(sum((_to_num(r.get("pnshSnCnt")) or 0) for r in all_rows))
    legal_fields_seen = any(k in r and _to_num(r[k]) is not None for r in all_rows for k in _LEGAL_KEYS)
    terms = re.compile(r'(위반|제재|소송|시정|법률|분쟁|형벌|과태료)')
    candidates = [f"[{a['no']}번] {a['name']}" for a in ACTIVE_APIS if terms.search(str(a.get("name") or ""))]
    empty = bundle.get("empty_apis", [])
    errors = [e.split(": ", 1)[0] for e in bundle.get("error_apis", [])]
    def matches(label, known):
        return label == known or label.startswith(known + " (")
    candidate_empty = [any(matches(label, c) for label in empty) for c in candidates]
    candidate_failed = [any(matches(label, c) for label in errors) for c in candidates]
    candidate_valid = any(any(matches(label, c) for label in bundle.get("raw_valid", {})) for c in candidates)
    if legal_fields_seen:
        status = "일부호출실패" if any(candidate_failed) else "자료확인"
    elif candidates and all(candidate_empty) and not any(candidate_failed):
        status = "확인완료_0건"
    elif any(candidate_failed):
        status = "일부호출실패" if any(candidate_empty) or candidate_valid else "호출실패"
    else:
        status = "정보부족"
    return {"브랜드명": m["brandNm"], "법적리스크집계": {"시정조치수": c_cnt, "민사소송패소수": l_cnt, "형벌선고수": p_cnt, "위반총합": c_cnt + l_cnt + p_cnt}, "법적리스크_데이터상태": status, "API원천데이터": loc_hits if loc_hits else "법 위반 제재 공시 이력 없음(확인 필요)"}

async def tool_simulate_startup_budget(args: dict) -> dict:
    m, err = _resolve_brand_master(args.get("brand_name", ""))
    if err:
        return err
    bundle = await _get_brand_apis_cached(m)
    raw_hits, _ = _filter_api_bucket(bundle, r'(부담|가맹금|교육|인테리어|비용|예치|보증|투자)', _COST_KEYS)
    summary = _compute_cost_summary([r for rows in raw_hits.values() for r in rows])
    raw = summary["_raw"]

    area_sqm = args.get("desired_area_sqm")
    area_py = args.get("desired_area_pyeong")
    if area_sqm is None and area_py is not None:
        area_sqm = round(float(area_py) * 3.3058, 1)
    elif area_sqm is None and raw["area"]:
        area_sqm = round(_to_num(raw["area"][0]) or raw["area"][0], 1)

    est_intrr = raw["tot_intrr"]
    intrr_basis = "공시 총 인테리어비용 기준"
    if area_sqm and raw["unit_intrr"] and raw["area"] and _to_num(raw["area"][0]):
        base_a = (raw["area"][0] + raw["area"][1]) / 2.0
        scale = float(area_sqm) / base_a
        if raw["tot_intrr"]:
            est_intrr = (raw["tot_intrr"][0] * scale, raw["tot_intrr"][1] * scale)
            intrr_basis = f"공시 기준면적({base_a:g}㎡) 대비 입력면적({area_sqm}㎡) 비례 환산"
    elif area_sqm and raw["unit_intrr"] and not raw["tot_intrr"]:
        est_intrr = (raw["unit_intrr"][0] * (float(area_sqm) / 3.3), raw["unit_intrr"][1] * (float(area_sqm) / 3.3))
        intrr_basis = f"단위면적(3.3㎡ 기준) × {area_sqm}㎡ 환산 추정"

    fee_sum = raw["fee_sum"]
    total_est = (fee_sum[0] + est_intrr[0], fee_sum[1] + est_intrr[1]) if (fee_sum and est_intrr) else (fee_sum or est_intrr)

    budget_check = None
    avail_man = args.get("available_budget_manwon")
    if avail_man is not None and total_est is not None:
        avail_th = float(avail_man) * 10.0
        diff_lo, diff_hi = avail_th - total_est[1], avail_th - total_est[0]
        status = "예산 내 가능" if diff_lo >= 0 else ("최소 기준 근접(부족 가능)" if diff_hi >= 0 else "예산 초과(부족)")
        budget_check = {
            "보유예산": _fmt_num_krw(avail_th),
            "판정": status,
            "과부족(예산-필요금)": f"{_fmt_num_krw(diff_lo)} ~ {_fmt_num_krw(diff_hi)}",
        }

    return {
        "브랜드명": m["brandNm"],
        "적용면적(㎡)": area_sqm,
        "초기부담금합계": _fmt_range_krw(fee_sum) or "미공시",
        "예상인테리어비용": _fmt_range_krw(est_intrr) or "미공시",
        "인테리어산출근거": intrr_basis,
        "예상초기투자총액": _fmt_range_krw(total_est) or "미공시",
        "예산적정성": budget_check,
        "유의사항": "임대 보증금·권리금·별도공사비는 미포함된 공정위 공시 기준 추정치입니다.",
    }

def _grade_from_pts(pts: int) -> str:
    return "높음" if pts >= 3 else ("보통" if pts >= 1 else "낮음")

async def tool_evaluate_brand_risk_metrics(args: dict) -> dict:
    bname = args.get("brand_name", "")
    m, err = _resolve_brand_master(bname)
    if err:
        return err

    ov, reg, hq, sales, costs, contract, legal, bundle = await asyncio.gather(
        tool_get_brand_overview({"brand_name": bname}),
        tool_get_brand_regional_distribution({"brand_name": bname}),
        tool_get_hq_financials({"brand_name": bname}),
        tool_get_brand_sales_vs_industry({"brand_name": bname}),
        tool_get_startup_costs({"brand_name": bname}),
        tool_get_contract_and_territory({"brand_name": bname}),
        tool_get_legal_risk_history({"brand_name": bname}),
        _get_brand_apis_cached(m),
    )
    if "오류" in ov:
        return ov

    score = 0
    risk_flags, good_flags = [], []
    api_connected = bool(bundle.get("raw_valid"))

    hq_diag = hq.get("재무진단요약", {})
    hq_pts = 0
    if hq_diag.get("자본잠식여부"):
        score += 3; hq_pts += 3; risk_flags.append("본사 자본잠식(자본총액 <= 0)")
    if hq_diag.get("영업적자여부"):
        score += 2; hq_pts += 2; risk_flags.append("본사 영업적자")
    if hq_diag.get("당기순손실여부"):
        score += 1; hq_pts += 1; risk_flags.append("본사 당기순손실")
    hq_fin_complete = bool(hq_diag.get("재무데이터_판정가능"))
    if hq_fin_complete and not hq_pts:
        good_flags.append("확인된 본사 재무 지표에서 적자·자본잠식 없음")

    leg_sum = legal.get("법적리스크집계", {})
    legal_data_status = legal.get("법적리스크_데이터상태", "정보부족")
    legal_data_confirmed = legal_data_status in ("자료확인", "확인완료_0건")
    leg_pts = 0
    if leg_sum.get("형벌선고수", 0) > 0:
        score += 3; leg_pts += 3; risk_flags.append(f"형벌 선고 이력 {leg_sum['형벌선고수']}건")
    if leg_sum.get("민사소송패소수", 0) > 0:
        score += 2; leg_pts += 2; risk_flags.append(f"민사소송 패소 이력 {leg_sum['민사소송패소수']}건")
    if leg_sum.get("시정조치수", 0) > 0:
        score += 1; leg_pts += 1; risk_flags.append(f"시정조치 이력 {leg_sum['시정조치수']}건")
    if leg_sum.get("위반총합", 0) == 0 and legal_data_confirmed:
        good_flags.append("공시 법 위반·제재 이력 0건")

    ov_sum = ov.get("집계요약", {})
    net_chg = ov_sum.get("최신연도_순증감")
    close_rt = ov_sum.get("최신연도_해지종료율(%)")
    growth_pts = 0
    if net_chg is not None:
        if net_chg < 0:
            score += 1; growth_pts += 1; risk_flags.append(f"최신연도 점포 순감({net_chg}개)")
        elif net_chg > 0:
            good_flags.append(f"최신연도 점포 순증(+{net_chg}개)")

    bench = sales.get("업종벤치마크", [])
    ind_end = _to_num(bench[0].get("종료해지율(%)")) if bench else None
    if close_rt is not None and ind_end is not None:
        if close_rt > ind_end:
            score += 1; growth_pts += 1
            risk_flags.append(f"해지종료율({close_rt}%)이 업종 평균({ind_end}%) 상회")
        else:
            good_flags.append(f"해지종료율({close_rt}%)이 업종 평균({ind_end}%) 이하")

    s_sum = sales.get("비교요약", {})
    sales_chg_pct = next((v for k, v in s_sum.items() if "평균매출증감률" in k and isinstance(v, (int, float))), None)
    if sales_chg_pct is not None and sales_chg_pct <= -10:
        score += 1; risk_flags.append(f"가맹점 평균매출 하락({sales_chg_pct}%)")
    if s_sum.get("표본과소주의"):
        risk_flags.append(f"매출 표본 비중 낮음({s_sum.get('매출표본비율')})")

    # --- [Q1=C] 자체 DB 4대 영역 (개폐점 · 자기잠식 · 지역 포화도 · 본사 배불리기) ---
    open_close_grade = _grade_from_pts(growth_pts) if (net_chg is not None or close_rt is not None) else "정보부족"
    open_close_reason = f"순증감 {net_chg:+d}개, 해지종료율 {close_rt}% (업종 {ind_end}%)" if (net_chg is not None and close_rt is not None) else "점포 증감 데이터 부족"

    cann_pts = 0
    cann_notes = []
    store_growth_pct = next((v for k, v in ov_sum.items() if "기간증감률" in k and isinstance(v, (int, float))), None)
    if sales_chg_pct is not None and sales_chg_pct < 0 and (store_growth_pct is None or store_growth_pct > 0):
        cann_pts += 2 if sales_chg_pct <= -10 else 1
        cann_notes.append(f"매출 {sales_chg_pct:+.1f}%")
    dist = reg.get("지역별분포", [])
    top_reg_share = dist[0]["비중(%)"] if dist else None
    tot_stores = reg.get("총점포수_지역합산", 0)
    if top_reg_share is not None and tot_stores >= 30 and top_reg_share >= 50:
        cann_pts += 1
        cann_notes.append(f"{dist[0]['지역']} 비중 {top_reg_share}%")
    cann_grade = _grade_from_pts(cann_pts) if (sales_chg_pct is not None or dist) else "정보부족"
    cann_reason = ", ".join(cann_notes) if cann_notes else "매출·지역 집중도 양호"

    sat_pts = 0
    sat_reason = "지역 분포·업종 비중 양호"
    ind_mid = str(m.get("indutyMlsfcNm") or "")
    if dist and ind_mid:
        top_area = dist[0]["지역"]
        try:
            ind_rows = query_industries(top_area, "균형")
            hit_ind = next((r for r in ind_rows if r["industry"] == ind_mid), None)
            if hit_ind and hit_ind.get("region_mix_pct") is not None and hit_ind.get("nation_mix_pct") is not None:
                diff_pp = float(hit_ind["region_mix_pct"]) - float(hit_ind["nation_mix_pct"])
                if diff_pp >= 3.0 or float(hit_ind["region_mix_pct"]) >= 25.0:
                    sat_pts = 2 if diff_pp >= 5.0 else 1
                sat_reason = f"주력지역({top_area}) {ind_mid} 비중 {hit_ind['region_mix_pct']}% (전국 대비 {diff_pp:+.1f}%p)"
        except Exception:
            sat_reason = "주력지역 업종 비중 조회 불가"
    sat_grade = _grade_from_pts(sat_pts) if dist else "정보부족"

    hq_greed_pts = 0
    op_rng = _parse_localized_range(hq_diag.get("본사영업이익률_추정(%)"))
    op_mid = (op_rng[0] + op_rng[1]) / 2.0 if op_rng else None
    if op_mid is not None:
        if op_mid >= 15.0 and (sales_chg_pct is not None and sales_chg_pct <= -5.0):
            hq_greed_pts = 3
        elif (op_mid >= 15.0) or (op_mid >= 8.0 and sales_chg_pct is not None and sales_chg_pct < 0):
            hq_greed_pts = 1
        greed_reason = f"본사 영업이익률 추정 {hq_diag.get('본사영업이익률_추정(%)')}" + (f", 가맹점 매출 {sales_chg_pct:+.1f}%" if sales_chg_pct is not None else "")
        greed_grade = _grade_from_pts(hq_greed_pts)
    else:
        greed_grade = "정보부족"
        greed_reason = "본사 영업이익률 산출 불가"

    db_4_areas = [
        {"영역": "개폐점", "등급": open_close_grade, "점수": growth_pts, "근거": open_close_reason},
        {"영역": "자기잠식", "등급": cann_grade, "점수": cann_pts, "근거": cann_reason},
        {"영역": "지역 포화도", "등급": sat_grade, "점수": sat_pts, "근거": sat_reason},
        {"영역": "본사 배불리기", "등급": greed_grade, "점수": hq_greed_pts, "근거": greed_reason},
    ]

    # --- [Q1=C] 표준 5대 영역 (API 연결 시 5개 모두 표시) ---
    hq_fin_grade = _grade_from_pts(hq_pts) if (hq_pts > 0 or hq_fin_complete) else "정보부족"
    hq_fin_reason = "재무 위험 지표 감지" if hq_pts else ("확인된 재무 지표에서 적자·자본잠식 없음" if hq_fin_complete else "핵심 재무 지표 결측으로 판정 불가")
    legal_grade = _grade_from_pts(leg_pts) if legal_data_confirmed else "정보부족"
    legal_reason = f"법 위반 총 {leg_sum.get('위반총합', 0)}건" if legal_data_confirmed else f"법 위반 API 상태: {legal_data_status}"
    std_5_areas = [
        {"영역": "본사 재무", "출처": "DB", "등급": hq_fin_grade, "근거": hq_fin_reason},
        {"영역": "법적 리스크", "출처": "API", "등급": legal_grade, "근거": legal_reason},
        {"영역": "초기 투자 부담", "출처": "API", "등급": "정보부족", "근거": "초기 투자 공시 확인 불가"},
        {"영역": "점포 성장", "출처": "DB", "등급": open_close_grade, "근거": open_close_reason},
        {"영역": "계약 투명성", "출처": "API", "등급": "정보부족", "근거": "계약·운영 공시 확인 불가"},
    ]
    cost_sum = costs.get("비용집계요약", {})
    tot_inv = _parse_localized_range(cost_sum.get("초기투자총액추정(부담금+인테리어)"))
    if tot_inv:
        mid_inv = (tot_inv[0] + tot_inv[1]) / 2.0
        inv_pts = 3 if mid_inv >= 200_000 else (1 if mid_inv >= 100_000 else 0)
        std_5_areas[2] = {"영역": "초기 투자 부담", "출처": "API", "등급": _grade_from_pts(inv_pts), "근거": f"추정 총액 {cost_sum.get('초기투자총액추정(부담금+인테리어)')}"}
    else:
        std_5_areas[2] = {"영역": "초기 투자 부담", "출처": "API", "등급": "정보부족", "근거": "초기 투자 공시 항목 부족"}
    c_info = contract.get("계약_상권_운영정보")
    has_contract = isinstance(c_info, dict) and len(c_info) > 0
    if has_contract:
        std_5_areas[4] = {"영역": "계약 투명성", "출처": "API", "등급": "낮음", "근거": f"계약·운영 공시 {len(c_info)}종 확인"}

    grade = "높음" if score >= 5 else (("보통" if score >= 2 else "낮음") if hq_fin_complete and legal_data_confirmed else "정보부족")
    return {
        "브랜드명": ov["브랜드마스터"]["브랜드명"],
        "산출_리스크_등급": grade,
        "정량_리스크_점수": score,
        "리스크_요인": risk_flags,
        "긍정_요인": good_flags,
        "API_연결여부": api_connected,
        "자체_4대영역_평가": db_4_areas,
        "표준_5대영역_평가": std_5_areas,
    }

async def tool_check_data_completeness(args: dict) -> dict:
    m, err = _resolve_brand_master(args.get("brand_name", ""))
    if err:
        return err
    bundle = await _get_brand_apis_cached(m)
    a_codes, m_codes = [], []
    for lbl, rows in bundle["raw_valid"].items():
        for row in rows:
            for k, v in row.items():
                vs = str(v).strip().upper() if v is not None else ""
                if vs in INSPECTION_CODE_MAP:
                    item = {"출처": lbl, "항목": FIELD_KOR_MAP.get(k, k), "코드": vs, "의미": INSPECTION_CODE_MAP[vs]}
                    (a_codes if vs.startswith("A") else m_codes).append(item)

    sales_info = await tool_get_brand_sales_vs_industry({"brand_name": m["brandNm"]})
    return {
        "브랜드명": m["brandNm"],
        "정상결측_A코드": a_codes,
        "확인대상_M코드": m_codes,
        "API_데이터_없음(0건)_수": len(bundle["empty_apis"]),
        "API_호출실패_수": len(bundle["error_apis"]),
        "표본크기_비고": sales_info.get("비교요약", {}),
    }

async def tool_compare_brands(args: dict) -> dict:
    names = [str(x).strip() for x in (args.get("brand_names") or []) if str(x).strip()]
    if len(names) < 2:
        return {"오류": "비교할 브랜드명을 2개 이상 입력해 주세요."}
    names = names[:3]

    async def _one(bn: str):
        ov, hq, sales, costs, legal, risk = await asyncio.gather(
            tool_get_brand_overview({"brand_name": bn}),
            tool_get_hq_financials({"brand_name": bn}),
            tool_get_brand_sales_vs_industry({"brand_name": bn}),
            tool_get_startup_costs({"brand_name": bn}),
            tool_get_legal_risk_history({"brand_name": bn}),
            tool_evaluate_brand_risk_metrics({"brand_name": bn}),
        )
        if "오류" in ov:
            return {"입력명": bn, "오류": ov["오류"]}
        trends = ov.get("연도별점포추이", [])
        latest_t = trends[0] if trends else {}
        return {
            "브랜드명": ov["브랜드마스터"]["브랜드명"],
            "업종": ov["브랜드마스터"].get("업종중분류"),
            "기준연도": ov["브랜드마스터"].get("가맹사업기준연도"),
            "가맹점수": latest_t.get("가맹점수"),
            "최신순증감": ov.get("집계요약", {}).get("최신연도_순증감"),
            "해지종료율(%)": ov.get("집계요약", {}).get("최신연도_해지종료율(%)"),
            "가맹점평균매출": latest_t.get("가맹점평균매출액(천원)"),
            "초기부담금합계": costs.get("비용집계요약", {}).get("초기부담금합계(인테리어제외)"),
            "총인테리어비용": costs.get("비용집계요약", {}).get("총인테리어비용"),
            "본사재무진단": hq.get("재무진단요약"),
            "법위반총합": legal.get("법적리스크집계", {}).get("위반총합"),
            "정량리스크등급": risk.get("산출_리스크_등급"),
        }

    compared = await asyncio.gather(*[_one(n) for n in names])
    return {"비교브랜드수": len(compared), "브랜드비교결과": list(compared)}

async def tool_generate_brand_pdf_report(args: dict) -> dict:
    if _REPORT_RUNNING:
        return {"오류": "이미 리포트 생성 파이프라인이 실행 중입니다."}
    bname = str(args.get("brand_name", "")).strip()
    ok = await generate_risk_report(bname)
    if not ok:
        return {"성공": False, "브랜드명": bname, "안내": "브랜드 미발견 또는 분석 제외 업종입니다."}
    return {
        "성공": True,
        "브랜드명": bname,
        "안내": "종합 리스크 보고서 본문 출력 및 PDF 저장·다운로드가 이미 완료되었습니다. 사용자에게 완료 안내만 간결히 전달하세요.",
    }

TOOL_HANDLERS = {
    "recommend_industries": tool_recommend_industries,
    "get_industry_detail": tool_get_industry_detail,
    "compare_industries": tool_compare_industries,
    "get_region_industry_share": tool_get_region_industry_share,
    "search_brands": tool_search_brands,
    "filter_brands_in_industry": tool_filter_brands_in_industry,
    "get_brand_overview": tool_get_brand_overview,
    "get_brand_regional_distribution": tool_get_brand_regional_distribution,
    "get_hq_financials": tool_get_hq_financials,
    "get_brand_sales_vs_industry": tool_get_brand_sales_vs_industry,
    "get_startup_costs": tool_get_startup_costs,
    "get_contract_and_territory": tool_get_contract_and_territory,
    "get_legal_risk_history": tool_get_legal_risk_history,
    "compare_brands": tool_compare_brands,
    "simulate_startup_budget": tool_simulate_startup_budget,
    "evaluate_brand_risk_metrics": tool_evaluate_brand_risk_metrics,
    "check_data_completeness": tool_check_data_completeness,
    "generate_brand_pdf_report": tool_generate_brand_pdf_report,
}

async def execute_tool(name: str, args: dict, caller: str = "llm") -> str:
    t0 = time.perf_counter()
    handler = TOOL_HANDLERS.get(name)
    if not handler:
        append_tool_log({
            "ts": datetime.now(KST).isoformat(timespec="seconds"),
            "caller": caller, "tool": name, "args": args,
            "duration_ms": 0.0, "ok": False, "summary": "등록되지 않은 툴",
        })
        return json.dumps({"오류": f"알 수 없는 도구: {name}"}, ensure_ascii=False)

    try:
        res_obj = await handler(args or {})
        dur = round((time.perf_counter() - t0) * 1000, 1)
        ok = not (isinstance(res_obj, dict) and "오류" in res_obj and len(res_obj) == 1)
        summary = res_obj.get("오류") if not ok else f"정상반환(keys={len(res_obj)})"
        append_tool_log({
            "ts": datetime.now(KST).isoformat(timespec="seconds"),
            "caller": caller, "tool": name, "args": args,
            "duration_ms": dur, "ok": ok, "summary": summary,
        })
        return json.dumps(res_obj, default=float, ensure_ascii=False)
    except Exception as e:
        dur = round((time.perf_counter() - t0) * 1000, 1)
        append_tool_log({
            "ts": datetime.now(KST).isoformat(timespec="seconds"),
            "caller": caller, "tool": name, "args": args,
            "duration_ms": dur, "ok": False, "summary": f"예외: {e}",
        })
        return json.dumps({"오류": f"도구 실행 예외({name}): {e}"}, ensure_ascii=False)

def _print_turn_tool_log(start_idx: int) -> None:
    turn_entries = tool_logs[start_idx:]
    if not turn_entries:
        return
    items = [f"{e['tool']}({e['duration_ms']}ms{'·실패' if not e['ok'] else ''})" for e in turn_entries]
    print(f"\n🔧 [이번 턴 사용 툴 {len(items)}건] {' -> '.join(items)} | 로그저장: {TOOL_LOG_FILE}")

# ==============================================================================
# 4-1. 리스크 보고서 시각화 모듈 (1-2, 3-1, 4-1, 4-2 + 자동 검증)
# ==============================================================================
def _fig_to_chart_dict(fig, title: str, caption: str = "", checks: list[str] | None = None) -> dict:
    buf = io.BytesIO()
    fig.savefig(buf, format="png", dpi=160, bbox_inches="tight", facecolor="white")
    plt.close(fig)
    png_bytes = buf.getvalue()
    return {
        "title": title,
        "png_bytes": png_bytes,
        "b64": base64.b64encode(png_bytes).decode("ascii"),
        "caption": caption,
        "checks": checks or [],
    }

def _chart_hq_financials(brand_name: str, hq: dict) -> dict | None:
    """1-2. 본사 재무 구간 추정 평균값 막대 + 공시 구간 범위선 (최근 2개 회계연도 비교 + 법인명 불일치 행 제외 안내)"""
    rows = hq.get("재무내역") or []
    if not rows:
        return None

    by_yr = {}
    for r in rows:
        yr = str(r.get("회계연도") or r.get("가맹사업기준연도") or "").strip()
        if yr and yr not in by_yr:
            by_yr[yr] = r
    picked_yrs = sorted(by_yr.keys())[-2:]
    if not picked_yrs:
        return None

    groups = [
        ("재무상태 (자산·자본·부채)", [("자산총액(천원)", "자산"), ("자본총액(천원)", "자본"), ("부채총액(천원)", "부채")]),
        ("손익현황 (매출·영업이익·순이익)", [("본사매출액(천원)", "매출액"), ("본사영업이익(천원)", "영업이익"), ("당기순이익(천원)", "당기순이익")]),
    ]
    colors = ["#93C5FD", "#1D4ED8"] if len(picked_yrs) == 2 else ["#1D4ED8"]
    if not any(_parse_localized_range(by_yr[yr].get(col_k)) is not None for yr in picked_yrs for _, metrics in groups for col_k, _ in metrics):
        return None

    fig, axes = plt.subplots(1, 2, figsize=(11.5, 4.5))
    for ax, (sub_title, metrics) in zip(axes, groups):
        all_vals = []
        for yr in picked_yrs:
            for col_k, _ in metrics:
                rng = _parse_localized_range(by_yr[yr].get(col_k))
                if rng:
                    all_vals.extend(rng)
        use_eok = not all_vals or max(abs(v) for v in all_vals) >= 100_000
        div = 100_000.0 if use_eok else 10.0
        unit_lbl = "억원" if use_eok else "만원"

        x = np.arange(len(metrics))
        width = 0.34 if len(picked_yrs) == 2 else 0.45
        offsets = [-width / 2, width / 2] if len(picked_yrs) == 2 else [0.0]

        used_labels = set()
        for idx, yr in enumerate(picked_yrs):
            c = colors[idx]
            for mi, (col_k, _) in enumerate(metrics):
                rng = _parse_localized_range(by_yr[yr].get(col_k))
                if not rng:
                    continue
                lo, hi = rng[0] / div, rng[1] / div
                mid_raw = (rng[0] + rng[1]) / 2.0
                mid = mid_raw / div
                xpos = x[mi] + offsets[idx]
                lbl = f"{yr}년" if yr not in used_labels else None
                if lbl:
                    used_labels.add(yr)

                ax.bar(xpos, mid, width=width * 0.85, color=c, alpha=0.88, edgecolor="#1E3A8A", linewidth=0.7, label=lbl, zorder=3)
                if hi - lo > 1e-6:
                    ax.errorbar(
                        xpos, mid, yerr=[[mid - lo], [hi - mid]],
                        fmt="none", ecolor="#0F172A", elinewidth=1.2, capsize=3.5, capthick=1.0, zorder=4,
                    )

                txt = _fmt_krw_short(mid_raw)
                if mid < 0:
                    y_pos = min(lo, mid)
                    ax.text(xpos, y_pos, txt, ha="center", va="top", fontsize=8.2, fontweight="bold", color="#991B1B")
                else:
                    y_pos = max(hi, mid)
                    ax.text(xpos, y_pos, txt, ha="center", va="bottom", fontsize=8.2, fontweight="bold", color="#0F172A")

        if any(v < 0 for v in all_vals):
            ax.axhline(0, color="#64748B", linewidth=0.9)
            ax.margins(y=0.22)
        else:
            max_hi = max((v / div for v in all_vals), default=1.0)
            ax.set_ylim(0, max_hi * 1.22 if max_hi > 0 else 1.0)

        ax.set_xticks(x)
        ax.set_xticklabels([m[1] for m in metrics], fontsize=9.5)
        ax.set_ylabel(f"금액 ({unit_lbl})", fontsize=9)
        ax.set_title(sub_title, fontsize=10.5, fontweight="bold")
        ax.grid(axis="y", linestyle=":", alpha=0.5, zorder=0)
        if ax.get_legend_handles_labels()[0]:
            ax.legend(frameon=True, fontsize=8.5, loc="upper right")

    excl_n = int(hq.get("법인명불일치_제외건수") or 0)
    excl_list = hq.get("법인명불일치_제외목록") or []
    base_note = "막대: 구간 추정 평균값(중앙값), 세로선: 공시 구간 범위(하한~상한)"
    note = (
        f"※ {base_note} | 법인명 불일치 재무 행 {excl_n}건({', '.join(excl_list)}) 제외 처리됨"
        if excl_n > 0 else
        f"※ {base_note} | 법인명 일치 재무 행 기준"
    )
    fig.suptitle(f"1-2. {brand_name} 본사 재무 현황 비교 ({' vs '.join(picked_yrs)})", fontsize=12, fontweight="bold", y=1.02)
    plt.tight_layout()
    return _fig_to_chart_dict(fig, "1-2 본사 재무 추정 평균값 비교", caption=note, checks=[note])

def _chart_sales_trend(brand_name: str, sales: dict) -> dict | None:
    """3-1. 가맹점 수(막대)+평균매출(꺾은선) 및 ㎡당 매출(꺾은선) 2개 차트 분리 (Q3=A, 최근 3개년)"""
    rows = sales.get("연도별평균매출추이") or []
    if not rows:
        return None
    rows_sorted = sorted(rows, key=lambda r: str(r.get("기준연도") or ""))[-3:]
    yrs = [str(r.get("기준연도") or "") for r in rows_sorted]
    frcs = [_parse_localized_range(r.get("가맹점수")) for r in rows_sorted]
    frcs_v = [((x[0] + x[1]) / 2.0 if x else np.nan) for x in frcs]
    sls = [_to_num(r.get("가맹점평균매출액(천원)")) for r in rows_sorted]
    ar_sls = [_to_num(r.get("면적당평균매출액(천원)")) for r in rows_sorted]

    if all(np.isnan(v) for v in frcs_v) and all(v is None for v in sls):
        return None

    x = np.arange(len(yrs))
    fig, (ax1, ax2) = plt.subplots(2, 1, figsize=(8.8, 6.4), gridspec_kw={"height_ratios": [1.15, 0.95]})

    bars = ax1.bar(x, [0 if np.isnan(v) else v for v in frcs_v], width=0.42, color="#93C5FD", edgecolor="#2563EB", label="가맹점 수(개)")
    for b, fv in zip(bars, frcs_v):
        if not np.isnan(fv):
            ax1.text(b.get_x() + b.get_width() / 2, b.get_height(), f"{int(round(fv)):,}개", ha="center", va="bottom", fontsize=8.5, color="#1E3A8A")
    ax1.set_xticks(x)
    ax1.set_xticklabels([f"{y}년" for y in yrs], fontsize=9.5)
    ax1.set_ylabel("가맹점 수 (개)", fontsize=9, color="#1E3A8A")
    ax1.set_title("① 가맹점 수 및 가맹점 평균매출 추이", fontsize=10.5, fontweight="bold")
    ax1.grid(axis="y", linestyle=":", alpha=0.5)
    ax1.margins(y=0.22)

    valid_sls = [(xi, v) for xi, v in zip(x, sls) if v is not None]
    ax1_r = ax1.twinx()
    if valid_sls:
        use_eok_s = max(abs(v) for _, v in valid_sls) >= 100_000
        div_s = 100_000.0 if use_eok_s else 10.0
        unit_s = "억원" if use_eok_s else "만원"
        sx = [p[0] for p in valid_sls]
        sy = [p[1] / div_s for p in valid_sls]
        ax1_r.plot(sx, sy, color="#DC2626", marker="o", linewidth=2.2, markersize=6, label=f"평균매출({unit_s})")
        for px, py, raw_v in zip(sx, sy, [p[1] for p in valid_sls]):
            ax1_r.text(px, py, _fmt_num_krw(raw_v), ha="center", va="bottom", fontsize=8.5, fontweight="bold", color="#991B1B")
        ax1_r.set_ylabel(f"가맹점 평균매출 ({unit_s})", fontsize=9, color="#991B1B")
        ax1_r.margins(y=0.28)
    else:
        ax1_r.set_yticks([])

    h1, l1 = ax1.get_legend_handles_labels()
    h2, l2 = ax1_r.get_legend_handles_labels()
    if h1 or h2:
        ax1.legend(h1 + h2, l1 + l2, loc="upper left", frameon=True, fontsize=8.5)

    valid_ar = [(xi, v) for xi, v in zip(x, ar_sls) if v is not None]
    ax2.set_xticks(x)
    ax2.set_xticklabels([f"{y}년" for y in yrs], fontsize=9.5)
    ax2.set_title("② 면적(㎡)당 평균매출 추이", fontsize=10.5, fontweight="bold")
    ax2.grid(axis="y", linestyle=":", alpha=0.5)
    if valid_ar:
        use_eok_a = max(abs(v) for _, v in valid_ar) >= 100_000
        div_a = 100_000.0 if use_eok_a else 10.0
        unit_a = "억원" if use_eok_a else "만원"
        ax_x = [p[0] for p in valid_ar]
        ax_y = [p[1] / div_a for p in valid_ar]
        ax2.plot(ax_x, ax_y, color="#059669", marker="s", linewidth=2.2, markersize=6, label=f"㎡당 평균매출({unit_a})")
        for px, py, raw_v in zip(ax_x, ax_y, [p[1] for p in valid_ar]):
            ax2.text(px, py, _fmt_num_krw(raw_v), ha="center", va="bottom", fontsize=8.5, fontweight="bold", color="#065F46")
        ax2.set_ylabel(f"㎡당 평균매출 ({unit_a})", fontsize=9, color="#065F46")
        ax2.margins(y=0.28)
        ax2.legend(loc="upper left", frameon=True, fontsize=8.5)
    else:
        ax2.text(0.5, 0.5, "면적당 평균매출 공시 데이터 없음", ha="center", va="center", transform=ax2.transAxes, fontsize=9.5, color="#64748B")
        ax2.set_yticks([])

    fig.suptitle(f"3-1. {brand_name} 평균매출 및 ㎡당 매출 추이 (최근 {len(yrs)}개년)", fontsize=12, fontweight="bold", y=1.01)
    plt.tight_layout()
    return _fig_to_chart_dict(fig, "3-1 평균매출 추이", caption="※ [32] 가맹점현황 기준 (원자료 천원 → 1억원 미만 만원, 1억원 이상 억원 표기)")

def _chart_store_churn(brand_name: str, ov: dict) -> dict | None:
    """4-1. 묶음 막대(신규개점 / 종료+해지 / 명의변경) + 가맹점수(꺾은선) & 순증감 자동 검증 (Q2=A)"""
    rows = ov.get("연도별점포추이") or []
    if not rows:
        return None
    rows_sorted = sorted(rows, key=lambda r: str(r.get("기준연도") or ""))[-5:]
    yrs = [str(r.get("기준연도") or "") for r in rows_sorted]
    frcs = [(_to_num(r.get("가맹점수")) or 0.0) for r in rows_sorted]
    new_c = [(_to_num(r.get("신규개점수")) or 0.0) for r in rows_sorted]
    close_c = [((_to_num(r.get("계약종료수")) or 0.0) + (_to_num(r.get("계약해지수")) or 0.0)) for r in rows_sorted]
    nm_c = [(_to_num(r.get("명의변경수")) or 0.0) for r in rows_sorted]
    nets = [int(round(n - c)) for n, c in zip(new_c, close_c)]

    ov_sum = ov.get("집계요약") or {}
    latest_net_summary = ov_sum.get("최신연도_순증감")
    net_ok = (latest_net_summary is None) or (nets[-1] == int(latest_net_summary))
    check_msg = f"순증감 검증({'일치' if net_ok else '불일치'}): 최신연도 신규({int(round(new_c[-1]))}) - 종료·해지({int(round(close_c[-1]))}) = {nets[-1]:+d}개 (명의변경 미차감)"

    x = np.arange(len(yrs))
    w = 0.25
    fig, ax1 = plt.subplots(figsize=(9.5, 4.6))
    b1 = ax1.bar(x - w, new_c, width=w, color="#2563EB", label="신규 개점")
    b2 = ax1.bar(x, close_c, width=w, color="#DC2626", label="종료+해지")
    b3 = ax1.bar(x + w, nm_c, width=w, color="#F59E0B", label="명의변경")
    for bars in (b1, b2, b3):
        for b in bars:
            h = b.get_height()
            if h > 0:
                ax1.text(b.get_x() + b.get_width() / 2, h, f"{int(round(h))}", ha="center", va="bottom", fontsize=7.5)

    ax1.set_xticks(x)
    ax1.set_xticklabels([f"{y}년\n(순증감 {n:+d})" for y, n in zip(yrs, nets)], fontsize=8.8)
    ax1.set_ylabel("변동 점포 수 (개)", fontsize=9)
    ax1.grid(axis="y", linestyle=":", alpha=0.5)
    ax1.margins(y=0.22)

    ax2 = ax1.twinx()
    ax2.plot(x, frcs, color="#0F766E", marker="o", linewidth=2.2, markersize=6, label="가맹점 수(개)")
    for xi, fv in zip(x, frcs):
        ax2.text(xi, fv, f"{int(round(fv)):,}개", ha="center", va="bottom", fontsize=8.5, fontweight="bold", color="#115E59")
    ax2.set_ylabel("전체 가맹점 수 (개)", fontsize=9, color="#115E59")
    ax2.margins(y=0.25)

    h1, l1 = ax1.get_legend_handles_labels()
    h2, l2 = ax2.get_legend_handles_labels()
    ax1.legend(h1 + h2, l1 + l2, loc="upper left", ncol=4, frameon=True, fontsize=8.2)

    close_rt = ov_sum.get("최신연도_해지종료율(%)")
    new_rt = ov_sum.get("최신연도_신규개점률(%)")
    nm_rt = ov_sum.get("최신연도_명의변경률(%)")
    sub_rates = f"최신연도 해지종료율 {close_rt}% | 신규개점률 {new_rt}% | 명의변경률 {nm_rt}%"
    fig.suptitle(f"4-1. {brand_name} 점포 증감 및 가맹점 수 추이", fontsize=12, fontweight="bold", y=1.01)
    ax1.set_title(sub_rates, fontsize=9.2, color="#334155")
    plt.tight_layout()
    return _fig_to_chart_dict(fig, "4-1 점포 증감 추이", caption=f"※ {check_msg}", checks=[check_msg])

def _chart_regional_dist(brand_name: str, reg: dict) -> dict | None:
    """4-2. 지역 분포 가로 막대 상위 6개 + 기타, 수도권 비중 및 합계 검증"""
    dist = reg.get("지역별분포") or []
    if not dist:
        return None
    dist_nonzero = [d for d in dist if (d.get("합계점포수") or 0) > 0]
    if not dist_nonzero:
        return None

    tot_sum = sum(d["합계점포수"] for d in dist_nonzero)
    tot_reported = int(reg.get("총점포수_지역합산") or tot_sum)
    official_tot = reg.get("공시_전체점포수")
    cap_pct = reg.get("수도권비중(%)")

    top6 = dist_nonzero[:6]
    rest = dist_nonzero[6:]
    items = [{"지역": d["지역"], "합계점포수": d["합계점포수"], "비중(%)": d["비중(%)"]} for d in top6]
    if rest:
        rest_cnt = sum(d["합계점포수"] for d in rest)
        items.append({
            "지역": f"기타 ({len(rest)}개 시·도)",
            "합계점포수": rest_cnt,
            "비중(%)": round(rest_cnt / tot_reported * 100, 1) if tot_reported > 0 else 0.0,
        })

    items_rev = list(reversed(items))
    labels = [it["지역"] for it in items_rev]
    vals = [it["합계점포수"] for it in items_rev]
    pcts = [it["비중(%)"] for it in items_rev]
    bar_colors = [
        "#94A3B8" if it["지역"].startswith("기타") else ("#2563EB" if it["지역"] in CAPITAL_REGIONS else "#64748B")
        for it in items_rev
    ]

    fig, ax = plt.subplots(figsize=(8.8, 4.2))
    bars = ax.barh(labels, vals, color=bar_colors, height=0.58)
    for b, v, p in zip(bars, vals, pcts):
        ax.text(v, b.get_y() + b.get_height() / 2, f" {v:,}개 ({p:.1f}%)", va="center", ha="left", fontsize=8.8)

    ax.set_xlabel("점포 수 (가맹+직영 합계, 개)", fontsize=9)
    ax.grid(axis="x", linestyle=":", alpha=0.5)
    ax.margins(x=0.22)

    if official_tot is not None:
        match_txt = "일치" if tot_sum == official_tot else f"차이(합계 {tot_sum} vs 전체 {official_tot})"
    else:
        match_txt = f"지역합산 {tot_sum}개"
    check_msg = f"총 점포수 {tot_sum:,}개 (전체 점포 검증: {match_txt}) | 수도권(서울·경기·인천) 비중: {cap_pct}%"
    fig.suptitle(f"4-2. {brand_name} 지역별 점포 분포 (상위 6개 + 기타)", fontsize=12, fontweight="bold", y=1.01)
    ax.set_title(f"파랑: 수도권(서울·경기·인천) | 합계 {tot_sum:,}개 | 수도권 비중 {cap_pct}%", fontsize=9.2, color="#334155")
    plt.tight_layout()
    return _fig_to_chart_dict(fig, "4-2 지역 분포", caption=f"※ {check_msg}", checks=[check_msg])

def generate_report_charts(brand_name: str, payload: dict) -> tuple[dict[str, dict], list[str]]:
    _init_korean_font()
    charts: dict[str, dict] = {}
    validations: list[str] = []

    builders = [
        ("1-2", lambda: _chart_hq_financials(brand_name, payload.get("get_hq_financials") or {})),
        ("3-1", lambda: _chart_sales_trend(brand_name, payload.get("get_brand_sales_vs_industry") or {})),
        ("4-1", lambda: _chart_store_churn(brand_name, payload.get("get_brand_overview") or {})),
        ("4-2", lambda: _chart_regional_dist(brand_name, payload.get("get_brand_regional_distribution") or {})),
    ]
    for key, fn in builders:
        try:
            ch = fn()
            if ch:
                charts[key] = ch
                validations.extend(ch.get("checks") or [])
        except Exception as e:
            validations.append(f"[{key} 시각화 생략: {e}]")
    return charts, validations

_CHART_SECTION_PATTERNS = {
    "1-2": r'^#{2,3}[^\n]*(?:1-2|본사\s*재무|재무[·\s]*법적)[^\n]*$',
    "3-1": r'^#{2,3}[^\n]*(?:3-1|평균\s*매출|수익성)[^\n]*$',
    "4-1": r'^#{2,3}[^\n]*(?:4-1|점포\s*증감|운영\s*안정성)[^\n]*$',
    "4-2": r'^#{2,3}[^\n]*(?:4-2|지역\s*분포|지역별)[^\n]*$',
}

def _ensure_chart_markers(md_text: str, charts: dict[str, dict]) -> str:
    text_out = md_text
    missing = [k for k in ("1-2", "3-1", "4-1", "4-2") if k in charts and f"[[CHART:{k}]]" not in text_out]
    if not missing:
        return text_out

    unplaced = []
    for key in missing:
        marker = f"[[CHART:{key}]]"
        pat = _CHART_SECTION_PATTERNS.get(key)
        m = re.search(pat, text_out, flags=re.M) if pat else None
        if not m:
            unplaced.append(marker)
            continue
        after = m.end()
        nxt = re.search(r'\n#{1,3}\s', text_out[after:])
        ins_pos = after + nxt.start() if nxt else len(text_out)
        text_out = text_out[:ins_pos].rstrip() + f"\n\n{marker}\n\n" + text_out[ins_pos:].lstrip("\n")

    if unplaced:
        text_out = text_out.rstrip() + "\n\n## 시각화 요약\n\n" + "\n\n".join(unplaced) + "\n"
    return text_out

def _display_markdown_with_charts(md_text: str, charts: dict[str, dict]) -> None:
    parts = re.split(r'\[\[CHART:([^\]]+)\]\]', md_text)
    for idx, part in enumerate(parts):
        if idx % 2 == 0:
            cleaned = clean_md(part).strip()
            if cleaned:
                display(Markdown(cleaned))
        else:
            ch = charts.get(part.strip())
            if ch:
                display(Image(data=ch["png_bytes"]))
                if ch.get("caption"):
                    display(Markdown(f"*{ch['caption']}*"))

# ==============================================================================
# 5. [2단계] 브랜드 종합 리스크 보고서 및 PDF 생성 (등록 툴 파이프라인 사용)
# ==============================================================================
RISK_PROMPT = """당신은 20년 경력의 프랜차이즈 창업 리스크 전문 애널리스트입니다. 제공된 공정거래위원회 가맹정보(전용 조회·집계 툴 실행 결과)만을 근거로 '신규 창업 종합 리스크 분석 보고서'를 깔끔한 마크다운(Markdown) 개조식으로 작성하십시오.
- [필수] 보고서 최상단 제목(# 브랜드명 신규 창업 종합 리스크 분석 보고서) 바로 아래에는 반드시 아래 형식처럼 각 항목을 줄바꿈하여 인용구(>) 요약 박스로 작성하십시오:
> - **분석 기준**: 공정거래위원회 가맹정보(Neon DB 및 실시간 API)
> - **브랜드명**: ○○○
> - **가맹본부**: ○○○ / **업종**: ○○ > ○○ (주요 품목: ○○)
> - **단위 표기**: 모든 금액 원데이터는 천원 단위(1억 원 미만은 만원, 1억 원 이상은 억원 환산), 면적은 ㎡(제곱미터) 단위 기준임
- [필수] 위 인용구 요약 박스 바로 아래에 `## 핵심 요약 (Executive Summary)` 섹션을 배치하되, **표(|)·소제목·인용구(>) 없이 정확히 3개의 불릿포인트(`- `)**로 증권사 리포트 요약처럼 총 공백 포함 약 500자 내외(각 불릿 150~180자)로 작성하십시오:
  - **종합 의견 및 본사 건전성**: 종합 리스크 등급(낮음/보통/높음/정보부족; 핵심 재무·법률 자료 미확인 시 정보부족), 본사 재무 규모·수익성·법 위반 이력 요약
  - **투자금 및 점포 성장·매출 추이**: 초기 투자금 합계·인테리어 비용, 가맹점 증감·신규/해지 및 평균매출 흐름 요약
  - **핵심 리스크 및 창업 전 점검포인트**: 가장 주의해야 할 리스크 요인과 계약 전 필수 확인 사항
- [필수] 마크다운 표(|) 작성 시 표의 첫 줄 앞과 마지막 줄 뒤에 반드시 빈 줄(줄바꿈 2회)을 넣으십시오.
- [필수] 단위 통일 규칙:
  1) **금액(천원 단위 통일)**: DB와 모든 API(전체 번호)의 금액 원데이터는 예외 없이 모두 '천원' 단위입니다. "단위 혼재 가능성"이나 "단위 확인 필요" 같은 추측 문구를 절대 쓰지 마십시오. 1억 원(100,000천원) 미만은 '만원(÷10)'으로만, 1억 원 이상은 '억원(÷100,000)'으로만 환산하고 이중 표기하지 마십시오. (사전 환산·집계 값을 우선 참고하십시오.)
  2) **면적(㎡ 단위 통일)**: 점포기준면적 등 모든 면적 수치는 예외 없이 제곱미터(`㎡`) 단위로 표기하십시오.
  3) **결측치 코드**: `A01~A04`, `M01~M07` 코드 설명이 데이터에 포함된 경우 해당 사유를 그대로 명시하고, 단순 미제공 항목은 '공시 데이터 미제공'으로 명시하십시오.
- [필수] 정량 일관성 및 시각화 삽입 규칙:
  1) `evaluate_brand_risk_metrics`의 `산출_리스크_등급`, `정량_리스크_점수`, `자체_4대영역_평가`, `표준_5대영역_평가`와 모순되는 등급을 임의로 작성하지 마십시오.
  2) `get_hq_financials`에서 `법인명불일치_제외건수 > 0`인 경우 제외 사실을 명시하고, `get_brand_overview`의 `해지종료율(%)`·`신규개점률(%)`·`명의변경률(%)`을 구분해 기재하십시오.
  3) 아래 4개 시각화 마커를 해당하는 섹션 끝부분에 단독 줄로 정확히 배치하십시오(다른 마커를 임의로 만들지 마십시오):
     - 본사 재무(`1-2`) 끝: `[[CHART:1-2]]`
     - 평균매출 추이(`3-1`) 끝: `[[CHART:3-1]]`
     - 점포 증감(`4-1`) 끝: `[[CHART:4-1]]`
     - 지역 분포(`4-2`) 끝: `[[CHART:4-2]]`
- [필수] '5-3. 핵심 체크리스트'는 소제목(**1) 본사 재무 확인**)과 하위 항목(- ☐ 확인 내용)을 계층 구조로 작성하십시오.
- 본문 구성: 핵심 요약(Executive Summary, 불릿 3개 약 500자 내외) → 1. 브랜드 개요 및 본사 재무·법적 건전성 / 2. 초기 투자비용 / 3. 수익성 및 고정비 / 4. 운영 안정성 및 계약·상권 보호 / 5. 종합 리스크 등급(낮음/보통/높음/정보부족) 및 핵심 체크리스트"""

async def generate_risk_report(brand_name: str) -> bool:
    global _REPORT_RUNNING
    print(f"\n🔍 [2단계 리스크 분석] '{brand_name}' 데이터 수집 시작...")
    m, err = _resolve_brand_master(brand_name)
    if err:
        print(f"⚠️ {err['오류']}")
        return False

    exact_name = m["brandNm"]
    _REPORT_RUNNING = True
    try:
        bundle = await _get_brand_apis_cached(m)
        print(f"✅ DB 조회 완료 ({exact_name}, 기준연도={m['jngBizCrtraYr']}, brandMnno={m['brandMnno']}, hqMnno={m['jnghdqrtrsMnno']})")
        print(f"   ℹ️ API 요약: 성공 {len(bundle['raw_valid'])}개 / 데이터 없음(0건) {len(bundle['empty_apis'])}개 / 호출 실패 {len(bundle['error_apis'])}개")
        if not bundle["raw_valid"] and bundle["diag_samples"]:
            for dk, dmeta in bundle["diag_samples"]:
                print(f"   🔎 [API 진단 샘플] {dk} -> {dmeta}")

        tool_names = [
            "get_brand_overview",
            "get_brand_regional_distribution",
            "get_hq_financials",
            "get_brand_sales_vs_industry",
            "get_startup_costs",
            "get_contract_and_territory",
            "get_legal_risk_history",
            "evaluate_brand_risk_metrics",
            "check_data_completeness",
        ]
        results = await asyncio.gather(*[execute_tool(tn, {"brand_name": exact_name}, caller="report_pipeline") for tn in tool_names])
        payload = {tn: json.loads(rs) for tn, rs in zip(tool_names, results)}

        charts, validations = generate_report_charts(exact_name, payload)
        print(f"📊 시각화 생성 완료 ({len(charts)}종: {', '.join(charts.keys()) or '없음'})")
        for vmsg in validations:
            print(f"   ✓ {vmsg}")

        print(f"\n🤖 {MODEL} 종합 리스크 보고서 생성 중 (스트리밍·최대 {MAX_OUTPUT_TOKENS:,} tokens)...\n" + "=" * 60)
        res = await call_claude(
            model=MODEL,
            max_tokens=MAX_OUTPUT_TOKENS,
            thinking={"type": "adaptive"},
            output_config={"effort": "low"},
            system=RISK_PROMPT,
            messages=[{"role": "user", "content": f"분석 브랜드: {exact_name}\n{json.dumps(payload, ensure_ascii=False, separators=(',', ':'), default=str)}"}],
        )
        record_usage(res.usage)
        print(f"✅ 생성 완료 (출력: {res.usage.output_tokens:,} tokens | stop_reason={res.stop_reason})")
        if res.stop_reason == "max_tokens":
            print("⚠️ 경고: 모델 최대 출력 한도(128,000)에 도달해 일부 내용이 잘렸을 수 있습니다.")

        raw_report = "\n".join(b.text for b in res.content if getattr(b, "type", None) == "text")
        report_text = _ensure_chart_markers(clean_md(raw_report), charts)
        _display_markdown_with_charts(report_text, charts)

        pdf_path = save_pdf(report_text, exact_name, charts=charts)
        print(f"\n📄 PDF 보고서 저장 완료: {os.path.abspath(pdf_path)}")
        try:
            files.download(pdf_path)
        except Exception as e:
            print(f"⚠️ 자동 다운로드 실패 (좌측 파일 탐색기에서 직접 다운로드 가능): {e}")
        return True
    finally:
        _REPORT_RUNNING = False

# ==============================================================================
# 6. LLM 18개 툴 스키마 · 대화형 상담·분석 루프
# ==============================================================================
CHAT_PROMPT = """당신은 외식업 예비 창업자가 1단계(업종 선정) → 브랜드 탐색·비교·시뮬레이션 → 2단계(종합 리스크 보고서 및 PDF)로 넘어가도록 돕는 상담 도우미입니다.
- 제외 업종(기타 외식, 기타 외국식, 주점, 음료, 커피, 아이스크림/빙수, 제과제빵)은 추천·분석에서 제외합니다.
- [핵심 원칙] 모든 수치·순위·비율·투자금·리스크 등급·결측 사유는 절대 임의로 계산하거나 추측하지 말고 반드시 제공된 전용 툴을 호출해 얻은 결과만 사용하십시오.
- 1단계(업종 결정): 사용자가 업종을 말하면 get_industry_detail / compare_industries / get_region_industry_share 등으로 지표를 확인해 마크다운 표(|)로 정리하고, 마지막에 "이 업종으로 진행하신다면 분석할 브랜드명(예: 교촌치킨, 맘스터치)을 입력해 주세요. 즉시 종합 리스크 보고서와 PDF를 생성해 드립니다."라고 안내합니다.
- 업종 내 브랜드 추천/필터 요청 시 filter_brands_in_industry 또는 search_brands를 사용하십시오.
- 브랜드 비교, 지역 분포, 예산 시뮬레이션, 정식 리포트 PDF 생성 요청 시 각각 compare_brands, get_brand_regional_distribution, simulate_startup_budget, generate_brand_pdf_report 도구를 호출하십시오.
- [필수] 마크다운 표(|) 작성 시 표 위아래에 반드시 빈 줄(엔터 2번)을 넣으십시오.
- 수익성(op_margin)은 가맹본부 평균이며 점주 개인 수익이 아님을 밝히고, 기준연도를 함께 안내하십시오."""

TOOLS = [
    {"name": "recommend_industries", "description": "외식업 업종을 가중치 점수 순으로 추천", "input_schema": {"type": "object", "properties": {"priority": {"type": "string", "enum": ["균형", "안정", "수익", "성장"]}, "region": {"type": "string", "enum": REGIONS, "description": "시/도 약칭"}, "top_n": {"type": "integer", "default": 3, "minimum": 1, "maximum": 8}}}},
    {"name": "get_industry_detail", "description": "특정 외식 업종의 지표와 순위 조회", "input_schema": {"type": "object", "properties": {"industry": {"type": "string", "enum": INDUSTRIES}, "region": {"type": "string", "enum": REGIONS}}, "required": ["industry"]}},
    {"name": "compare_industries", "description": "2개 이상 외식 업종의 핵심 지표를 나란히 비교 집계", "input_schema": {"type": "object", "properties": {"industries": {"type": "array", "items": {"type": "string", "enum": INDUSTRIES}, "minItems": 2}, "region": {"type": "string", "enum": REGIONS}}, "required": ["industries"]}},
    {"name": "get_region_industry_share", "description": "특정 시/도의 외식 업종별 가맹점 수와 전국 대비 비중(%) 조회", "input_schema": {"type": "object", "properties": {"region": {"type": "string", "enum": REGIONS}}, "required": ["region"]}},
    {"name": "search_brands", "description": "키워드나 업종으로 브랜드 후보 목록(브랜드명, 법인명, 관리번호, 기준연도) 검색", "input_schema": {"type": "object", "properties": {"keyword": {"type": "string"}, "industry": {"type": "string"}, "limit": {"type": "integer", "default": 10, "minimum": 1, "maximum": 20}}}},
    {"name": "filter_brands_in_industry", "description": "특정 업종 내에서 점포수·평균매출·순증감·해지율 조건으로 브랜드 상위 목록 필터 조회", "input_schema": {"type": "object", "properties": {"industry": {"type": "string", "enum": INDUSTRIES}, "min_stores": {"type": "integer", "default": 0}, "max_stores": {"type": "integer"}, "sort_by": {"type": "string", "enum": ["가맹점수", "평균매출", "순증감", "해지율낮은순"], "default": "가맹점수"}, "limit": {"type": "integer", "default": 10, "minimum": 1, "maximum": 20}}, "required": ["industry"]}},
    {"name": "get_brand_overview", "description": "브랜드 기본 개요, 직영/가맹 비율 및 연도별 점포 추이 집계", "input_schema": {"type": "object", "properties": {"brand_name": {"type": "string"}}, "required": ["brand_name"]}},
    {"name": "get_brand_regional_distribution", "description": "특정 브랜드의 17개 시/도별 가맹·직영점 분포 및 수도권 비중(%) 조회", "input_schema": {"type": "object", "properties": {"brand_name": {"type": "string"}}, "required": ["brand_name"]}},
    {"name": "get_hq_financials", "description": "가맹본부 재무제표(자산·자본·부채·매출·영업이익·순이익) 및 부채비율/적자 여부 조회", "input_schema": {"type": "object", "properties": {"brand_name": {"type": "string"}, "hq_mnno": {"type": "string"}}}},
    {"name": "get_brand_sales_vs_industry", "description": "브랜드 가맹점 연평균·면적당 매출 추이 및 업종 벤치마크·표본비율 비교", "input_schema": {"type": "object", "properties": {"brand_name": {"type": "string"}}, "required": ["brand_name"]}},
    {"name": "get_startup_costs", "description": "실시간 API에서 가맹비·교육비·보증금·인테리어·점포기준면적(㎡) 조회 및 합산", "input_schema": {"type": "object", "properties": {"brand_name": {"type": "string"}}, "required": ["brand_name"]}},
    {"name": "get_contract_and_territory", "description": "실시간 API에서 계약기간·영업지역·고용·운영 조건 조회", "input_schema": {"type": "object", "properties": {"brand_name": {"type": "string"}}, "required": ["brand_name"]}},
    {"name": "get_legal_risk_history", "description": "실시간 API에서 시정조치·민사소송 패소·형벌 선고 건수 집계", "input_schema": {"type": "object", "properties": {"brand_name": {"type": "string"}}, "required": ["brand_name"]}},
    {"name": "compare_brands", "description": "2~3개 브랜드의 점포수·매출·투자비·본사재무·법위반·리스크등급을 나란히 비교", "input_schema": {"type": "object", "properties": {"brand_names": {"type": "array", "items": {"type": "string"}, "minItems": 2, "maxItems": 3}}, "required": ["brand_names"]}},
    {"name": "simulate_startup_budget", "description": "희망 면적(㎡ 또는 평)과 보유 예산(만원)으로 예상 초기 투자비와 과부족 계산", "input_schema": {"type": "object", "properties": {"brand_name": {"type": "string"}, "desired_area_sqm": {"type": "number"}, "desired_area_pyeong": {"type": "number"}, "available_budget_manwon": {"type": "number"}}, "required": ["brand_name"]}},
    {"name": "evaluate_brand_risk_metrics", "description": "재무·법위반·점포증감·폐점률·표본지표를 고정 룰로 산출해 리스크 등급(낮음/보통/높음/정보부족) 반환", "input_schema": {"type": "object", "properties": {"brand_name": {"type": "string"}}, "required": ["brand_name"]}},
    {"name": "check_data_completeness", "description": "결측치 점검코드(A01~A04, M01~M07)와 미제공 API·표본 주의 여부 진단", "input_schema": {"type": "object", "properties": {"brand_name": {"type": "string"}}, "required": ["brand_name"]}},
    {"name": "generate_brand_pdf_report", "description": "특정 브랜드의 종합 리스크 분석 보고서를 생성·출력하고 PDF 파일로 저장", "input_schema": {"type": "object", "properties": {"brand_name": {"type": "string"}}, "required": ["brand_name"]}},
]

GENERIC_WORDS = {
    "창업", "외식", "음식", "맛집", "밥집", "국밥", "배달", "포장", "홀",
    "혼밥", "초보", "소자본", "프랜차이즈", "가맹점", "본사", "메뉴", "추천",
    "비교", "순위", "점수", "업종", "지역", "비용", "수익", "안정", "성장", "균형",
    "떡볶이", "돈까스", "김밥", "햄버거", "파스타", "우동", "라멘", "족발", "보쌈",
    "삼겹살", "고기", "회", "초밥", "마라탕", "쌀국수", "칼국수", "냉면", "국수",
}

def _query_brand_match(cand: str, allow_contains: bool = False) -> str | None:
    if not cand or len(cand) > 25 or cand.isdigit():
        return None
    tokens = set(cand.split())
    non_brand_vocab = set(INDUSTRIES) | set(REGIONS) | set(REGION_ALIASES) | set(PRIORITY) | GENERIC_WORDS
    if tokens <= non_brand_vocab:
        return None

    esc = cand.replace("\\", "\\\\").replace("%", "\\%").replace("_", "\\_")
    no_space = cand.replace(" ", "")
    rows = q_all(
        'SELECT "brandNm" FROM "브랜드 모음"."[11]브랜드 목록 정보[KEY]" '
        'WHERE LOWER(REPLACE("brandNm", \' \', \'\')) = LOWER(:ns) '
        'ORDER BY (LOWER("brandNm") = LOWER(:exact)) DESC, "jngBizCrtraYr" DESC LIMIT 1',
        ns=no_space, exact=cand
    )
    if rows:
        return rows[0]["brandNm"]

    if len(cand) >= 2:
        cond = '"brandNm" ILIKE :pat ESCAPE \'\\\'' if allow_contains else '"brandNm" ILIKE :prefix ESCAPE \'\\\''
        rows = q_all(
            f'SELECT "brandNm" FROM "브랜드 모음"."[11]브랜드 목록 정보[KEY]" '
            f'WHERE {cond} '
            'ORDER BY ("brandNm" ILIKE :prefix ESCAPE \'\\\') DESC, LENGTH("brandNm") ASC, "jngBizCrtraYr" DESC LIMIT 1',
            pat=f"%{esc}%", prefix=f"{esc}%"
        )
        if rows:
            return rows[0]["brandNm"]
    return None

def detect_brand(text_in: str) -> str | None:
    if any(w in text_in for w in ("말고", "빼고", "제외", "아닌", "비교", "차이", "왜", "업종", "순위", "점수", "예산", "평", "㎡", "분포", "지역", "많아", "이상", "이하", "상위", "결측")):
        return None
    explicit_brand_req = bool(re.search(r'(리스크|분석|보고서|pdf|브랜드)', text_in, re.I))
    s = re.sub(r'[?!.,~"\'()\[\]]+', ' ', text_in)
    base = re.sub(
        r'(?:리스크|분석|해주세요|해줘|알려주세요|알려줘|보여주세요|보여줘|어떤가요|어때요|어때|찾아줘|보고서|pdf|브랜드|조회|추천|확인|좀)',
        ' ', s, flags=re.I
    )
    base = re.sub(r'\s+', ' ', base).strip()
    if not base:
        return None

    if hit := _query_brand_match(base, allow_contains=explicit_brand_req):
        return hit

    trimmed = re.sub(r'(?:인가요|이에요|예요|이요|으로|에서|은|는|이|가|을|를|로|도|만|요)+$', '', base).strip()
    if trimmed and trimmed != base:
        return _query_brand_match(trimmed, allow_contains=explicit_brand_req)
    return None

def trim_messages(messages: list, max_items: int = 200) -> None:
    if len(messages) <= max_items:
        return
    cutoff = len(messages) - max_items
    for i in range(cutoff, len(messages)):
        if messages[i].get("role") == "user" and isinstance(messages[i].get("content"), str):
            del messages[:i]
            return

async def ask_industry_chat(messages: list, allow_tools: bool = True) -> str:
    for _ in range(20):
        resp = await call_claude(
            model=MODEL,
            max_tokens=MAX_OUTPUT_TOKENS,
            thinking={"type": "disabled"},
            system=CHAT_PROMPT,
            tools=TOOLS,
            tool_choice={"type": "auto"} if allow_tools else {"type": "none"},
            messages=messages,
        )
        record_usage(resp.usage)
        messages.append({"role": "assistant", "content": resp.content})
        if resp.stop_reason != "tool_use":
            return "".join(b.text for b in resp.content if getattr(b, "type", None) == "text")

        tool_blocks = [b for b in resp.content if getattr(b, "type", None) == "tool_use"]
        tool_results = await asyncio.gather(*[execute_tool(b.name, b.input, caller="llm") for b in tool_blocks])
        messages.append({
            "role": "user",
            "content": [
                {"type": "tool_result", "tool_use_id": b.id, "content": rs}
                for b, rs in zip(tool_blocks, tool_results)
            ],
        })
    return "도구 호출 횟수 제한에 도달했습니다. 질문을 조금 더 구체적으로 입력해 주세요."

async def handle_turn(user_text: str, messages: list):
    start_log_idx = len(tool_logs)

    if brand := detect_brand(user_text):
        ok = await generate_risk_report(brand)
        _print_turn_tool_log(start_log_idx)
        if ok:
            messages.extend([
                {"role": "user", "content": f"'{brand}' 브랜드 리스크 분석 요청"},
                {"role": "assistant", "content": f"'{brand}' 분석 보고서 및 PDF 생성 완료"},
            ])
            trim_messages(messages)
            display(Markdown("> 💡 **추가 안내**: 비교할 다른 브랜드명이나 업종이 있다면 계속 입력해 주세요. (종료: `종료`)"))
        else:
            display(Markdown("> 💡 **안내**: 다른 외식업 브랜드명이나 업종(예: `치킨`, `추천해줘`)을 입력해 주세요."))
        return

    found_ind = [i for i in INDUSTRIES if i in user_text]
    region = normalize_region(next((r for r in (*REGION_ALIASES.keys(), *REGIONS) if r in user_text), None))
    priority = next((k for k in PRIORITY if k in user_text), "균형")
    skip_router = any(w in user_text for w in (
        "말고", "빼고", "제외", "아닌", "비교", "차이", "왜", "브랜드", "매장", "점포",
        "가맹점", "매출", "예산", "평", "㎡", "비중", "점유율", "분포", "개 이상",
        "상위", "찾아", "검색", "pdf", "보고서", "리스크", "재무", "법위반", "결측"
    )) or len(found_ind) >= 2

    saved_len = len(messages)
    try:
        if not skip_router and (found_ind or "추천" in user_text):
            data = (
                await execute_tool("get_industry_detail", {"industry": found_ind[0], "region": region}, caller="router")
                if found_ind
                else await execute_tool("recommend_industries", {"region": region, "priority": priority, "top_n": 3}, caller="router")
            )
            messages.append({"role": "user", "content": f"사용자 질문: {user_text}\n\n[DB 조회 결과]\n{data}"})
            reply = await ask_industry_chat(messages, allow_tools=False)
        else:
            messages.append({"role": "user", "content": user_text})
            reply = await ask_industry_chat(messages, allow_tools=True)
        trim_messages(messages)
        display(Markdown(clean_md(reply)))
        _print_turn_tool_log(start_log_idx)
    except Exception:
        del messages[saved_len:]
        raise

# ==============================================================================
# 7. 통합 실행 루프 & 종료 시 누적 툴·토큰 리포트
# ==============================================================================
print(f"🍔 [외식 프랜차이즈 통합 창업 상담·리스크 분석기] 등록 툴 {len(TOOLS)}개 | 활성 API {len(ACTIVE_APIS)}개 로드 완료 (종료: '종료' 또는 'q')\n")
display(Markdown(
    "> **상담 도우미**: 외식업 창업을 준비 중이시군요. 먼저 외식업 안에서 어느 업종(예: 치킨, 피자, 한식)을 생각하고 계세요? 아직 못 정하셨다면 `추천해줘`라고 말씀해 주세요.  \n"
    "> (이미 정한 브랜드가 있다면 `교촌치킨`, `홍콩반점`처럼 브랜드명을 바로 입력하시면 종합 리스크 보고서와 PDF를 즉시 생성합니다. `교촌치킨 vs BHC 비교`, `한식 중 가맹점 100개 이상 브랜드 추천` 같은 질문도 가능합니다.)"
))

messages = []
try:
    while True:
        user_text = input("\n나: ").strip()
        if user_text.lower() in ("", "종료", "exit", "quit", "q"):
            print("👋 상담을 종료합니다.")
            break
        try:
            await handle_turn(user_text, messages)
        except Exception as e:
            print(f"⚠️ 처리 중 오류가 발생했습니다: {e}\n다시 시도하거나 다른 질문을 입력해 주세요.")
finally:
    total = usage["input"] + usage["output"]
    cost = usage["cost_usd"]
    print(f"ㅈn{'='*65}\n📊 [누적 토큰 리포트] 호출: {usage['calls']:,}회 | 입력: {usage['input']:,} | 출력: {usage['output']:,} | 총합: {total:,} tokens (약 ${cost:.5f} / {cost*1450:.2f}원)")

    print(f"\n🔧 [누적 툴 사용 리포트] 총 실행: {len(tool_logs):,}회 | 로그 파일: {os.path.abspath(TOOL_LOG_FILE)}")
    if tool_logs:
        stat = {}
        for lg in tool_logs:
            s = stat.setdefault(lg["tool"], {"cnt": 0, "ok": 0, "ms": 0.0})
            s["cnt"] += 1
            s["ok"] += 1 if lg["ok"] else 0
            s["ms"] += lg["duration_ms"]
        for tname, s in sorted(stat.items(), key=lambda x: x[1]["cnt"], reverse=True):
            avg_ms = s["ms"] / s["cnt"]
            print(f"   - {tname}: {s['cnt']}회 (성공 {s['ok']}/{s['cnt']}, 평균 {avg_ms:.1f}ms)")
    print("=" * 65)
````
## 5. 실행 방법

1. Google Colab에서 새 노트북을 엽니다.
2. 아래 필수 설정의 Colab Secrets를 등록합니다.
3. API 카탈로그 CSV 파일을 런타임에 업로드합니다. 파일이 없으면 코드가 업로드 창을 엽니다.
4. 최종본 Python 파일의 전체 내용을 Colab 코드 셀에 붙여 넣고 실행합니다. 이 코드는 Colab의 IPython 환경과 최상위 비동기 실행을 사용하므로 일반 터미널에서 python 파일.py로 실행하는 방식은 지원되지 않을 수 있습니다.
5. 셀에 표시되는 안내에 따라 업종이나 브랜드명을 입력합니다. 브랜드를 입력하면 대화형 분석을 진행하고, 종합 보고서 및 PDF 생성 요청 시 보고서 파일을 생성합니다.
6. 상담을 마칠 때는 종료, q, exit, quit 중 하나를 입력합니다. PDF는 현재 Colab 작업 폴더에 저장되고 다운로드를 시도합니다.

## 6. 필수 설정

### Colab Secrets

Colab의 왼쪽 패널에서 열쇠 아이콘을 선택해 다음 Secret을 등록합니다.

| Secret 이름 | 용도 |
|---|---|
| NEON_DATABASE_URL | Neon PostgreSQL 연결 문자열 |
| ANTHROPIC_API_MODEL2 | Anthropic API 키 |
| DATA_GO_KR_API_KEY | 공공데이터포털 API 서비스 키 |

키 값은 소스 코드에 직접 입력하지 말고 Colab Secrets에 보관합니다. 데이터베이스 연결 문자열에는 Neon에서 발급한 실제 연결 문자열을 입력해야 합니다.

### API 카탈로그 CSV

기본 파일명은 **ftc_franchise_api_catalog_105_End_Point_URL.csv**입니다. 이 파일에서 API 번호, 서비스명, Endpoint 및 서비스 오퍼레이션 정보를 읽어 활성 API 목록을 구성합니다. 컬럼명이 코드가 기대하는 형식과 다르면 API 목록 로드가 실패할 수 있습니다.

## 7. 데이터 출처 및 유의사항

### 데이터 출처

- **Neon PostgreSQL**: 브랜드 목록, 가맹·직영 점포 추이, 본사 재무, 브랜드 매출 및 업종 통계 등 코드에서 조회하는 데이터베이스 자료
- **공정거래위원회 가맹사업 정보공개 API**: API 카탈로그 CSV에 정의된 엔드포인트에서 조회하는 가맹금, 계약·운영, 법 위반 등 공시 자료
- **Anthropic Claude API**: 조회 결과를 바탕으로 자연어 보고서를 작성하는 데 사용합니다. 도구 결과와 분석 대상 브랜드 정보가 보고서 생성 요청에 포함됩니다.

### 유의사항

- 데이터가 없는 경우와 API 호출 실패를 구분하며, 핵심 자료가 부족하면 리스크 등급을 정보부족으로 표시합니다.
- 초기 투자비는 공시된 비용을 바탕으로 한 추정치입니다. 임대 보증금, 권리금, 별도 공사비 등은 포함되지 않을 수 있습니다.
- 본사 영업이익률과 업종 평균매출은 점주 개인의 예상 수익을 의미하지 않습니다. 본사·업종 평균 지표와 개별 점포의 실제 수익은 다를 수 있습니다.
- 본사 재무 자료는 브랜드 목록의 법인명과 다른 재무 행을 제외합니다. 과거 상호 변경 등이 있는 경우 일부 과거 행이 분석에서 빠질 수 있습니다.
- 분석은 공시 자료와 코드에 정의된 규칙을 바탕으로 한 참고 정보입니다. 창업 전 최신 공시 원문, 계약 조건, 상권 및 실제 비용을 별도로 확인해야 합니다.
- API·데이터베이스의 제공 범위와 기준연도에 따라 조회 결과가 달라질 수 있습니다.


