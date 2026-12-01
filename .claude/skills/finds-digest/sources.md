# 찾은 글 출처 목록

찾기를 시작할 곳의 목록입니다. 소개할 자료 자체는 매번 직접 열어 확인합니다(SKILL.md 3단계). 이 목록은 실행할 때마다 고쳐 갑니다. 쓸모가 없던 곳은 지우고, 좋은 곳을 찾으면 더합니다.

`확인`은 그 출처가 실제로 있고 성격이 적힌 대로인지 본 날짜입니다. `미확인`은 아직 열어 보지 못한 것이니, 첫 실행에서 열어 보고 날짜를 채우거나 지웁니다.

## 플랫폼과 색인

| 출처 | 무엇을 찾나 | 확인 |
|---|---|---|
| J-STAGE (www.jstage.jst.go.jp) | 일본 학회지 최신 호. 『日本語の研究』(日本語学会, browse/nihongonokenkyu) 등. 『日本語の研究』는 ‘ジャーナル フリー’로 전문 무료이고, 호가 발행 반년쯤 뒤에 올라온다(22巻1号: 발행 2026-04-01, 공개 2026-10-01) | 2026-12-01 |
| KCI 한국학술지인용색인 (www.kci.go.kr) | 국내 학회지 최신 논문 목록. `poArtiSearList.kci`에 `poSearchBean.queryText`(검색어)와 `poSearchBean.sortName=PUBI_DT`를 POST로 보내면 최신순 목록이 나온다. 다만 『국어사연구』 43호, 『국어학』 119호, 『한글』 87(3), 『한국어학』 113호는 원문 미리보기만 되고 전문 내려받기는 막혀 있다. 같은 논문이 earticle(www.earticle.net)에서는 유료 | 2026-12-01. 최근 국어사 논문은 원문이 공개되지 않아 소개하기 어렵다 |
| CiNii Research (cir.nii.ac.jp) | 일본 기관 리포지터리의 공개 논문, 학위논문 | 미확인 |
| 국립국어원·각 대학 리포지터리 | 학위논문, 보고서 | 미확인 |
| DOAJ (doaj.org) | 오픈 액세스 학술지 찾기 | 미확인 |
| LingBuzz, arXiv(cs.CL) | 프리프린트. 역사언어학 계산 방법론 | 미확인 |
| LINGUIST List (linguistlist.org) | 새 책·학술지 목차 공지, 서평(무료). 최신 공지는 McGill 집계 페이지(www.mcgill.ca/linguistics/aggregator/sources/3)에서 훑기 쉽다 | 2026-12-01 |
| 대학 기관 리포지터리(bepress 등) | 영어권 대학의 공개 학위논문. 예: University of South Carolina Scholar Commons(scholarcommons.sc.edu/etd) | 2026-12-01 |
| Zenodo (zenodo.org) | 학회 발표 자료, 프리프린트. HTML 페이지는 봇 차단(403)이 잦으니 API(`/api/records/<id>`)로 연다 | 2026-12-01 |

## 출판사

| 출처 | 무엇을 찾나 | 확인 |
|---|---|---|
| Language Science Press (langsci-press.org) | 모든 책이 오픈 액세스. 총서 Advances in Historical Linguistics(catalog/series/ahl), History and Philosophy of the Language Sciences | 2026-11-23 |
| 국내 출판사 신간(태학사, 역락, 박이정 등) | 국어사·문헌 관련 새 책. 출판사 소개문만 읽게 되므로 `based_on: 소개문` | 미확인 |
| 일본 출판사 신간(ひつじ書房, 汲古書院 등) | 일본어사·한문훈독 관련 새 책 | 미확인 |

## 학술지 메모

- MDPI 『Languages』: 오픈 액세스(CC BY). 권호 페이지(www.mdpi.com/2226-471X/<권>/<호>)에 역사언어학 논문과 특집이 자주 실린다. 2026-12-01 확인.
- 『语言科学』(journal15.magtechjournal.com/Jwk_yykx): 논문 페이지에서 전문 PDF를 로그인 없이 받을 수 있다. 저자 이름은 HTML에 비어 있으니 PDF 첫 쪽에서 옮긴다. 2026-12-01 확인.
- John Benjamins(benjamins.com, jbe-platform.com)와 Cambridge(cambridge.org)는 클라우드 환경에서 사이트 쪽 봇 차단(Cloudflare 403)으로 열리지 않는다. 서지는 Crossref API(api.crossref.org/works/<DOI>)로 볼 수 있지만, 페이지를 열어 확인한 것이 아니므로 소개하지 않는다. 2026-12-01.

- 『訓点語と訓点資料』(訓点語学会, ISSN 0454-6652): 2026-11-23 검색으로는 J-STAGE에 최근 호가 있는지 확인하지 못했습니다. 옛 호 일부는 국립국회도서관 디지털 컬렉션에 있습니다.
- Cahiers de Linguistique Asie Orientale(Brill): 최근 호는 구독제로 보입니다. 2007년 이전 호는 Persée에서 무료로 볼 수 있다고 합니다(위키백과 기준, 미확인). 새 호는 목차 소식으로만 쓰고 원칙적으로 소개하지 않습니다.
- 유료 학술지(Diachronica, Journal of Historical Linguistics 등)는 오픈 액세스로 공개된 개별 논문만 소개합니다.

## 블로그와 글 플랫폼

| 출처 | 무엇을 찾나 | 확인 |
|---|---|---|
| note.com | 일본어로 쓴 언어사·방언·한문훈독 글. 검색어로 찾고 유료 글은 공개 부분만 | 플랫폼만 확인. 2026-09-15부터 일부 해시태그 페이지가 AI 추천 키워드 페이지로 바뀌었다는 공지가 있어, 태그 페이지보다 검색어로 찾습니다 |
| hellog〜英語史ブログ (user.keio.ac.jp/~rhotta/hellog/) | 堀田隆一의 영어사 블로그. 일반언어학·언어 변화 이론 쪽 | 2026-11-23 |
| Language Log (languagelog.ldc.upenn.edu) | 중국어 문자·어휘사 글이 자주 올라옴 | 미확인 |
| 국내 연구자 블로그, 브런치, 학회 소식란 | 국어사 글 | 미확인 |

## 검색어 견본

언어마다 돌리고, 기간을 좁히는 말(“2026年”, “최근”)을 붙입니다. 한 분야에 몰리지 않게 위에서부터 고루 씁니다.

- 한국어: 국어사 논문, 중세국어 문법 변화, 차자표기 구결 새 연구, 어휘사 어원 연구, 방언사, 이두 향찰 해독, 한국어 계통론
- 일본어: 日本語史 論文 公開, 上代日本語 新刊, 訓点資料 研究, 琉球語 歴史, 語彙史, 文法史, 日本語 系統
- 중국어: 汉语史 论文, 上古汉语 构拟, 汉语语法化, 出土文献 语言, 方言史
- 영어: historical linguistics open access 2026, Old Korean, Old Japanese, Middle Chinese reconstruction new, Transeurasian debate, language contact Northeast Asia, grammaticalization East Asian languages, Language Science Press new book
