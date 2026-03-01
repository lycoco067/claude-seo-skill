# Claude Code SEO/GEO 최적화 스킬

Claude Code에서 `/seo` 명령어로 웹사이트의 SEO와 GEO(AI 검색) 최적화를 자동화합니다.

## 설치

```bash
# 1. 저장소 클론
git clone https://github.com/YOUR_USERNAME/claude-seo-skill.git

# 2. 스킬 파일 복사
mkdir -p ~/.claude/commands
cp claude-seo-skill/seo.md ~/.claude/commands/
```

## 사용법

```bash
# Claude Code 실행 후
/seo
```

## 기능

### SEO 최적화
- 메타 태그 자동 생성 (title, description, keywords)
- Open Graph 태그 (Facebook, 카카오톡 공유)
- Twitter Card 태그
- Canonical URL
- robots.txt 최적화
- sitemap.xml 동적 생성
- Schema.org 구조화 데이터

### GEO 최적화 (AI 검색)
- AI 크롤러 허용 (GPTBot, Google-Extended, PerplexityBot)
- llms.txt 생성 (LLM용 사이트 설명)
- max-snippet:-1 설정 (AI 전체 인용 허용)
- 콘텐츠 최신성 메타데이터

### 검색 엔진 등록 안내
- Google Search Console 설정 방법
- 네이버 검색어드바이저 설정 방법
- 사이트맵 제출 방법

## Schema.org 지원 타입

| 타입 | 용도 |
|------|------|
| Organization | 조직 정보 |
| WebSite | 사이트 검색 |
| Course | 온라인 강좌 |
| Article | 블로그 포스트 |
| FAQPage | FAQ 페이지 |
| HowTo | 가이드/튜토리얼 |
| BreadcrumbList | 브레드크럼 |

## 적용 예시

### 컨트롤러
```ruby
def show
  set_seo_meta(
    title: @post.title,
    description: @post.excerpt,
    type: "article"
  )
end
```

### 뷰
```erb
<% content_for :schema do %>
  <%= render_article_schema(@post) %>
<% end %>
```

## 참고 자료

- [Google SEO 스타터 가이드](https://developers.google.com/search/docs/beginner/seo-starter-guide?hl=ko)
- [네이버 검색 최적화 가이드](https://searchadvisor.naver.com/guide/seo-basic-intro)
- [GEO 2026 가이드](https://searchengineland.com/mastering-generative-engine-optimization-in-2026-full-guide-469142)

## 라이선스

MIT
