# 엑셀 데이터 필터링 프로그램

## 📋 개요
특정 원본 엑셀 파일에서 필요한 조건에 맞는 행(Row)과 열(Column)만 추출하여 새로운 엑셀 파일로 저장하는 Python 프로그램입니다.

## 🚀 사용 방법

### 방법 1: Windows EXE 파일 사용 (권장)

**Windows 사용자를 위한 간편한 방법:**

1. Windows 컴퓨터에서 프로젝트 파일을 다운로드
2. 필수 라이브러리 설치:
   ```cmd
   pip install -r requirements.txt
   pip install pyinstaller
   ```
3. EXE 파일 생성:
   ```cmd
   pyinstaller --onefile --name=ExcelFilter --clean excel_filter.py
   ```
4. `dist` 폴더의 `ExcelFilter.exe` 파일 사용
5. `source_data.xlsx` 파일을 `ExcelFilter.exe`와 같은 폴더에 배치
6. `ExcelFilter.exe`를 더블클릭하여 실행

**자세한 내용은 `배포_가이드.md` 파일을 참조하세요.**

### 방법 2: Python 스크립트 직접 실행

#### 1. 필수 라이브러리 설치
프로그램을 실행하기 전에 필요한 Python 라이브러리를 설치해야 합니다:

```bash
pip install -r requirements.txt
```

또는 개별 설치:
```bash
pip install pandas openpyxl
```

#### 2. 샘플 데이터 생성 (테스트용)
테스트를 위한 샘플 데이터를 생성하려면:

```bash
python create_sample_data.py
```

이 명령어는 `source_data.xlsx` 파일을 생성합니다.

#### 3. 메인 프로그램 실행
데이터 필터링 프로그램을 실행하려면:

```bash
python excel_filter.py
```

## 📁 파일 구조

- **excel_filter.py**: 메인 프로그램 (데이터 필터링 및 정리)
- **create_sample_data.py**: 샘플 데이터 생성 스크립트
- **build_exe.py**: EXE 파일 빌드 스크립트
- **requirements.txt**: 필수 라이브러리 목록
- **README.md**: 프로그램 사용 설명서
- **배포_가이드.md**: Windows EXE 파일 배포 가이드
- **source_data.xlsx**: 원본 데이터 파일 (입력)
- **filtered_result.xlsx**: 필터링된 결과 파일 (출력)
- **dist/ExcelFilter.exe**: Windows 실행 파일 (빌드 후 생성)

## ⚙️ 프로그램 기능

### 1. 입력 설정
- **파일명**: `source_data.xlsx` (현재 경로에 위치)
- **시트명**: 첫 번째 시트를 기본으로 읽음 (변수로 변경 가능)

### 2. 데이터 처리
- **열 필터링**: 지정한 컬럼만 추출 (예: 날짜, 이벤트명, 수량, 비고)
- **행 필터링**: 조건에 맞는 행만 추출 (예: 수량 > 0)
- **데이터 정렬**: 날짜 기준 오름차순 정렬

### 3. 출력 설정
- **파일명**: `filtered_result.xlsx`
- **포맷팅**: 
  - 헤더에 파란색 배경 + 흰색 굵은 글씨
  - 모든 열의 너비 자동 조절

## 🔧 커스터마이징 가이드

### 필터링 조건 변경
`excel_filter.py` 파일에서 다음 부분을 수정하세요:

```python
# 추출할 컬럼 변경
selected_columns = ['날짜', '이벤트명', '수량', '비고']

# 행 필터링 조건 변경
df_filtered = df_filtered[df_filtered['수량'] > 0]

# 정렬 기준 변경
sort_column = '날짜'
```

### 행 필터링 예시
```python
# 수량이 10 이상인 경우
df_filtered = df_filtered[df_filtered['수량'] >= 10]

# 특정 이벤트명만
df_filtered = df_filtered[df_filtered['이벤트명'] == '특정이벤트']

# 특정 날짜 이후
df_filtered = df_filtered[df_filtered['날짜'] >= '2024-01-01']

# 복합 조건 (수량 > 0 AND 비고가 있는 경우)
df_filtered = df_filtered[(df_filtered['수량'] > 0) & (df_filtered['비고'].notna())]
```

## 📊 샘플 데이터 구조

생성되는 샘플 데이터는 다음과 같은 구조를 가집니다:

| 날짜 | 이벤트명 | 수량 | 비고 | 담당자 | 지역 |
|------|----------|------|------|--------|------|
| 2024-01-15 | 신년 이벤트 | 150 | 성공적 진행 | 김철수 | 서울 |
| 2024-01-20 | 설날 특별 행사 | 0 | 취소됨 | 이영희 | 부산 |
| ... | ... | ... | ... | ... | ... |

필터링 후에는 **날짜, 이벤트명, 수량, 비고** 컬럼만 남고, **수량 > 0**인 행만 추출됩니다.

## ⚠️ 주의사항

1. **Python 설치 필요**: Python 3.6 이상이 설치되어 있어야 합니다.
2. **라이브러리 설치**: pandas와 openpyxl이 설치되어 있어야 합니다.
3. **파일 경로**: 프로그램은 현재 작업 디렉토리에서 파일을 찾습니다.
4. **컬럼명 일치**: 필터링할 컬럼명이 원본 파일의 컬럼명과 정확히 일치해야 합니다.

## 🐛 문제 해결

### Python이 설치되지 않은 경우
macOS에서 Python이 설치되지 않았다면:
1. [Python 공식 웹사이트](https://www.python.org/downloads/)에서 다운로드
2. 또는 Homebrew 사용: `brew install python`

### 라이브러리 설치 오류
```bash
# pip 업그레이드
pip install --upgrade pip

# 라이브러리 재설치
pip install --force-reinstall pandas openpyxl
```

### 파일을 찾을 수 없다는 오류
- 현재 작업 디렉토리를 확인하세요
- `source_data.xlsx` 파일이 프로그램과 같은 폴더에 있는지 확인하세요

## 🎯 EXE 파일 배포

Windows에서 바로 실행 가능한 EXE 파일을 만들려면:

1. **Windows 환경 필요**: macOS에서 빌드한 파일은 Windows에서 실행 불가
2. **빌드 방법**: `배포_가이드.md` 참조
3. **배포 패키지**: ExcelFilter.exe + source_data.xlsx + 사용설명서.txt

**중요**: 현재 macOS에서 생성된 실행 파일은 macOS 전용입니다. Windows용 EXE는 Windows 환경에서 빌드해야 합니다.

## 📝 라이선스
이 프로그램은 자유롭게 사용, 수정, 배포할 수 있습니다.
