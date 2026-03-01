# /seo - SEO & GEO 최적화 자동화

웹사이트의 검색 엔진 최적화(SEO)와 AI 검색 최적화(GEO)를 자동으로 설정합니다.

## 사용법

```
/seo
/seo https://example.com
```

## 워크플로우

### Phase 1: 정보 수집

사용자에게 다음 정보를 요청합니다:

```
AskUserQuestion:
  question: "SEO/GEO 최적화를 진행할 웹사이트의 프로덕션 도메인을 입력해주세요."
  header: "도메인"
  options:
    - label: "직접 입력"
      description: "https://example.com 형식으로 입력"
```

추가 질문:
- 사이트 이름 (한글)
- 사이트 설명 (1-2문장)
- 주요 키워드 (쉼표 구분)
- Twitter/X 핸들 (선택)

### Phase 2: SEO 기본 설정

#### 2.1 SEO 헬퍼 모듈 생성

`app/helpers/seo_helper.rb` 생성:

```ruby
module SeoHelper
  SITE_NAME = "사이트명".freeze
  SITE_URL = "https://도메인".freeze
  DEFAULT_DESCRIPTION = "사이트 설명".freeze
  DEFAULT_KEYWORDS = "키워드1, 키워드2".freeze
  DEFAULT_IMAGE = "/og-image.png".freeze

  # 메타 태그 설정
  def set_seo_meta(options = {})
    @seo_title = options[:title]
    @seo_description = options[:description]
    @seo_keywords = options[:keywords]
    @seo_image = options[:image]
    @seo_type = options[:type] || "website"
    @seo_canonical = options[:canonical]
    @seo_noindex = options[:noindex] || false
  end

  # 타이틀, description, OG, Twitter 메타 태그
  def render_seo_meta_tags
    # ... 구현
  end

  # Schema.org 구조화된 데이터
  def render_organization_schema
  def render_course_schema(course)      # 교육 사이트
  def render_article_schema(post)       # 블로그
  def render_faq_schema(faqs)           # FAQ
  def render_howto_schema(steps)        # 가이드
  def render_breadcrumb_schema(items)   # 브레드크럼
  def render_website_schema             # 사이트 검색
end
```

#### 2.2 레이아웃 수정

`app/views/layouts/application.html.erb` 헤드에 추가:

```erb
<title><%= seo_title %></title>
<%= render_seo_meta_tags %>
<%= render_geo_meta_tags %>
<%= render_organization_schema %>
<%= render_website_schema %>
<%= yield :schema %>
<%= render_google_analytics %>
```

#### 2.3 ApplicationController에 헬퍼 추가

```ruby
class ApplicationController < ActionController::Base
  include SeoHelper
end
```

### Phase 3: robots.txt 최적화

`public/robots.txt` 생성:

```
# 모든 검색 엔진 허용
User-agent: *
Allow: /

# 비공개 페이지 차단
Disallow: /admin/
Disallow: /mypage/
Disallow: /cart
Disallow: /checkout
Disallow: /api/

# AI 크롤러 허용 (GEO 최적화)
User-agent: GPTBot
Allow: /

User-agent: Google-Extended
Allow: /

User-agent: PerplexityBot
Allow: /

User-agent: anthropic-ai
Allow: /

User-agent: ClaudeBot
Allow: /

# 사이트맵
Sitemap: https://도메인/sitemap.xml

# LLM용 사이트 설명
LLMsTxt: https://도메인/llms.txt
```

### Phase 4: Sitemap 동적 생성

#### 4.1 컨트롤러 생성

`app/controllers/sitemaps_controller.rb`:

```ruby
class SitemapsController < ApplicationController
  def index
    respond_to do |format|
      format.xml { render layout: false }
    end
  end
end
```

#### 4.2 뷰 생성

`app/views/sitemaps/index.xml.erb`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  <% @urls.each do |url| %>
  <url>
    <loc><%= url[:loc] %></loc>
    <lastmod><%= url[:lastmod].iso8601 %></lastmod>
    <changefreq><%= url[:changefreq] %></changefreq>
    <priority><%= url[:priority] %></priority>
  </url>
  <% end %>
</urlset>
```

#### 4.3 라우트 추가

```ruby
get "sitemap.xml", to: "sitemaps#index", defaults: { format: :xml }
```

### Phase 5: GEO (AI 검색) 최적화

#### 5.1 llms.txt 생성

`public/llms.txt`:

```markdown
# 사이트명

> 사이트 한줄 설명

## 사이트 개요
[사이트 상세 설명]

## 주요 서비스
- 서비스 1
- 서비스 2

## 대상
- 대상 1
- 대상 2

## 연락처
- 웹사이트: https://도메인
```

#### 5.2 GEO 메타 태그

```ruby
def render_geo_meta_tags
  tags = []
  # AI가 전체 콘텐츠 인용 가능
  tags << tag.meta(name: "robots", content: "max-image-preview:large, max-snippet:-1, max-video-preview:-1")
  tags << tag.meta(name: "category", content: "카테고리")
  safe_join(tags, "\n")
end
```

#### 5.3 콘텐츠 최신성 메타

```ruby
def render_freshness_meta(published_at:, modified_at:)
  tags = []
  tags << tag.meta(property: "article:published_time", content: published_at.iso8601)
  tags << tag.meta(property: "article:modified_time", content: modified_at.iso8601)
  safe_join(tags, "\n")
end
```

### Phase 6: 주요 페이지에 SEO 적용

각 컨트롤러 액션에 `set_seo_meta` 호출:

```ruby
def index
  set_seo_meta(
    title: "페이지 제목",
    description: "페이지 설명",
    keywords: "키워드1, 키워드2"
  )
end

def show
  set_seo_meta(
    title: @post.title,
    description: @post.excerpt,
    type: "article"
  )
end
```

### Phase 7: Schema.org 구조화 데이터 적용

뷰 파일 상단에 추가:

```erb
<% content_for :schema do %>
  <%= render_article_schema(@post) %>
  <%= render_breadcrumb_schema([
    { name: "홈", url: "/" },
    { name: "블로그", url: "/blog" },
    { name: @post.title, url: "/blog/#{@post.id}" }
  ]) %>
<% end %>
```

### Phase 8: 환경변수 설정 안내

`.env.sample`에 추가:

```bash
# SEO & Analytics
GOOGLE_SITE_VERIFICATION=your_code
NAVER_SITE_VERIFICATION=your_code
GA_MEASUREMENT_ID=G-XXXXXXXXXX
```

### Phase 9: 검색 엔진 등록 안내

최적화 완료 후 사용자에게 안내:

---

## 검색 엔진 등록 가이드

### Google Search Console

1. https://search.google.com/search-console 접속
2. **속성 추가** → 도메인 입력
3. **HTML 태그** 인증 방식 선택
4. `content` 값 복사 → `.env`에 추가:
   ```
   GOOGLE_SITE_VERIFICATION=복사한_코드
   ```
5. 배포 후 **확인** 클릭
6. **색인 → Sitemaps** → `https://도메인/sitemap.xml` 제출

### 네이버 검색어드바이저

1. https://searchadvisor.naver.com 접속
2. **웹마스터 도구** → **사이트 추가**
3. 도메인 입력
4. **HTML 태그** 인증 방식 선택
5. `content` 값 복사 → `.env`에 추가:
   ```
   NAVER_SITE_VERIFICATION=복사한_코드
   ```
6. 배포 후 **확인** 클릭
7. **요청 → 사이트맵 제출** → `https://도메인/sitemap.xml`

### Kakao OG 캐시 초기화

공유 이미지 변경 시:
1. https://developers.kakao.com/tool/debugger/sharing 접속
2. URL 입력 → **디버그** 클릭
3. **캐시 초기화**

### SEO 검증 도구

| 도구 | URL |
|------|-----|
| SEO Site Checkup | https://seositecheckup.com |
| Google Rich Results | https://search.google.com/test/rich-results |
| Facebook Debugger | https://developers.facebook.com/tools/debug |

---

## 체크리스트

- [ ] SEO 헬퍼 모듈 생성
- [ ] 레이아웃에 메타 태그 추가
- [ ] robots.txt 최적화
- [ ] sitemap.xml 동적 생성
- [ ] llms.txt 생성 (GEO)
- [ ] 주요 페이지에 SEO 설정
- [ ] Schema.org 구조화 데이터
- [ ] 배포
- [ ] Google Search Console 등록
- [ ] 네이버 검색어드바이저 등록
- [ ] 사이트맵 제출

## 참고 자료

### SEO 가이드
- [Google SEO 스타터 가이드](https://developers.google.com/search/docs/beginner/seo-starter-guide?hl=ko)
- [네이버 검색 최적화 가이드](https://searchadvisor.naver.com/guide/seo-basic-intro)

### GEO 가이드
- [Google AI 검색 최적화](https://developers.google.com/search/blog/2025/05/succeeding-in-ai-search)
- [Mastering GEO in 2026](https://searchengineland.com/mastering-generative-engine-optimization-in-2026-full-guide-469142)
- [LLMrefs GEO Guide](https://llmrefs.com/generative-engine-optimization)

## 핵심 GEO 원칙

1. **AI 크롤러 허용**: robots.txt에서 GPTBot, Google-Extended 등 허용
2. **llms.txt**: LLM이 사이트를 이해할 수 있는 설명 파일
3. **Schema.org**: 구조화된 데이터로 AI가 정보 추출 용이
4. **콘텐츠 최신성**: `article:modified_time` 메타 태그
5. **max-snippet:-1**: AI가 전체 콘텐츠 인용 가능
6. **직접적 답변**: 섹션 시작에 핵심 정보 배치
7. **명확한 제목**: H1, H2, H3 논리적 계층 사용
