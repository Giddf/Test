(https://garrettjavalia.github.io/assets/beejs_guide_to_network_programming/html/split-wide/%EC%8B%9C%EC%8A%A4%ED%85%9C-%EC%BD%9C%EC%9D%B4-%EC%95%84%EB%8B%88%EB%A9%B4-%EC%A3%BD%EC%9D%8C%EC%9D%84.html)
https://learn.microsoft.com/ko-kr/windows/win32/api/winsock2/nf-winsock2-wsapoll 윈도우 소켓 api 함수정보
네트워크 관련 정보

1️⃣ struct lws_context_creation_info

📘 서버 생성 시 설정 정보 구조체 — lws_create_context()에 넘김

struct lws_context_creation_info {
    int port;                          // listen 포트 (예: 9000)
    const char *iface;                 // 바인드할 인터페이스 (예: "eth0")
    const struct lws_protocols *protocols;  // 프로토콜 배열
    const struct lws_extension *extensions; // 확장 목록
    const char *ssl_cert_filepath;     // SSL 인증서 경로
    const char *ssl_private_key_filepath; // SSL 키 경로
    const char *ssl_ca_filepath;       // 클라이언트 인증용 CA
    int gid, uid;                      // 권한 설정
    void *user;                        // 사용자 데이터
    int options;                       // 설정 플래그들 (LWS_SERVER_OPTION_xxx)
    int ka_time, ka_probes, ka_interval; // TCP keepalive 설정
    int max_http_header_data;          // HTTP 헤더 최대 크기
    int timeout_secs;                  // 연결 타임아웃
};

2️⃣ struct lws_context

🧠 서버 전체 상태를 대표하는 구조체
listen socket, pollfd 배열, 가상호스트 목록, 플러그인 등을 모두 관리함

struct lws_context {
    struct lws_context_creation_info info;  // 생성 시 전달된 설정 복제본
    const char *iface;                      // 네트워크 인터페이스 이름
    struct lws_vhost *vhost_list;           // 가상호스트 리스트
    struct lws_pollfd *fds;                 // poll()에 등록된 모든 fd
    int count_threads;                      // 이벤트 루프 스레드 수
    int max_fds;                            // pollfd 배열 최대 크기
    const struct lws_extension *extensions; // WebSocket 확장 목록
    struct lws_plugin *plugin_list;         // 동적 플러그인 목록
    void *user_space;                       // 사용자 전역 데이터
    int service_tid;                        // 메인 서비스 스레드 ID
    int interrupted;                        // 종료 요청 플래그
};

3️⃣ struct lws_vhost

🧩 가상호스트 (Virtual Host) — 포트, 도메인, 프로토콜별 설정

struct lws_vhost {
    struct lws_vhost *vhost_next;           // 다음 vhost (링크드 리스트)
    struct lws_context *context;            // 상위 context
    const char *name;                       // 호스트명
    const struct lws_protocols *protocols;  // 지원 프로토콜 배열
    const struct lws_extension *extensions; // 확장
    int listen_port;                        // 리슨 포트
    void *user;                             // 사용자 정의 데이터
    struct lws *conn_list;                  // 연결 리스트
    int options;                            // SSL, redirect 등 설정 플래그
    struct lws_vhost *same_port_vhost_list; // 같은 포트 공유하는 vhost
};

4️⃣ struct lws_protocols

💬 프로토콜 정의 구조체 — 이름, 콜백, 세션별 데이터 크기

struct lws_protocols {
    const char *name;                       // 예: "echo-protocol"
    lws_callback_function *callback;        // 이벤트 콜백 함수
    size_t per_session_data_size;           // 연결당 유지할 사용자 데이터 크기
    size_t rx_buffer_size;                  // 수신 버퍼 크기
    unsigned int id;                        // 내부 식별자
    void *user;                             // 프로토콜 전용 데이터
};

5️⃣ struct lws_extension

🧩 WebSocket 확장(Extension) 정의

struct lws_extension {
    const char *name;                       // 예: "permessage-deflate"
    lws_extension_callback_function *callback; // 확장 핸들러
    const char *client_offer;               // 클라이언트 협상 문자열
};

6️⃣ struct lws

🚀 개별 WebSocket 연결의 핵심 구조체
(소켓 1개당 1개씩 존재, 메모리 동적할당됨)

struct lws {
    struct lws_context *context;            // 상위 context
    struct lws_vhost *vhost;                // 소속 vhost
    struct lws_protocols *protocol;         // 사용중인 프로토콜
    lws_sockfd_type desc_sockfd;            // 커널 소켓 fd
    void *user_space;                       // per-session 데이터 (malloc됨)
    unsigned char *rxflow_buffer;           // 수신 버퍼
    unsigned char *txflow_buffer;           // 송신 버퍼
    size_t rxflow_len;                      // 수신 데이터 길이
    size_t txflow_len;                      // 송신 데이터 길이
    uint8_t ws_opcode;                      // 현재 프레임 opcode
    uint8_t state;                          // 연결 상태 (handshake, open 등)
    uint8_t ws_mask[4];                     // 클라이언트 마스크 키
    size_t ws_payload_len;                  // 현재 프레임 payload 길이
    struct lws *tsi_next;                   // 다음 연결 (링크드 리스트)
    void *opaque_parent_data;               // 부모 객체 데이터
};

7️⃣ struct lws_pollfd

🧩 poll()용 파일디스크립터 관리 구조체

struct lws_pollfd {
    int fd;         // 파일 디스크립터
    short events;   // POLLIN, POLLOUT 등
    short revents;  // poll() 결과 이벤트
};

8️⃣ struct lws_plugin

🔌 동적 플러그인 관리용 노드

struct lws_plugin {
    struct lws_plugin *list;                // 다음 플러그인
    void *dlhandle;                         // DLL 핸들
    const char *name;                       // 플러그인 이름
    int (*init)(struct lws_context *context, struct lws_plugin *); // 초기화 함수
    void (*destroy)(struct lws_context *context); // 해제 함수
};

9️⃣ struct lws_conn

💾 내부 연결 상태 캐시 (private-lib-core)
struct lws 안에 통합되어 관리되지만, 세부 연결정보를 따로 분리함.

struct lws_conn {
    int sockfd;
    int bound_port;
    uint8_t protocol_index;
    uint8_t established:1;
    uint8_t closing:1;
    uint8_t pending_write:1;
};


  struct lws_context_creation_info vinfo = {0};
  vinfo.vhost_name = "default";
  vinfo.port = 8090;
  vinfo.protocols = g_protocols;
  g_vh = lws_create_vhost(g_ctx, &vinfo);
  if (!g_vh) return -1;

  return 0;







  https://libwebsockets.org/lws-api-doc-main/html/md_READMEs_2README_8lifecycle.html#autotoc_md292 <- 이벤트 다루기
  https://libwebsockets.org/lws-api-doc-main/html/md_READMEs_2README_8coding.html#vhosts <- vhost 관련
  https://libwebsockets.org/lws-api-doc-main/html/group__service.html <- 이벤트관련 epoll() 
}



lws_sorted_usec_list / lws_sul로 부르지만 같은 개념):

struct lws_sorted_usec_list {

struct lws_dll2 list; — 내부 정렬 리스트(링크) 노드

lws_usec_t us; — 깨울 시각(모노토닉, usec)

sul_cb_t cb; — 타이머 만기 시 호출될 콜백 함수 포인터

uint32_t latency_us; — 지연 측정/디버깅 용 필드

}




int poll(struct pollfd *fds, int nfds, int timeout);
 
#define LWS_POLLHUP (0x18)
#define LWS_POLLIN (1)
#define LWS_POLLOUT (4)
#else
struct lws_pollfd;
struct sockaddr_in;
#endif
#else
#define lws_pollfd pollfd
#define LWS_POLLHUP (POLLHUP | POLLERR)
#define LWS_POLLIN (POLLIN)
#define LWS_POLLOUT (POLLOUT)
#endif
#endif

pollup ==24 연결끊김
lws_cancel_service() 즉시 시행
