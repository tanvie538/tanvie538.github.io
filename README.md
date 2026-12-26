[composio_copilotkit_h_t_ng_to_n_di_n_cho_ai_agent.html](https://github.com/user-attachments/files/36855547/composio_copilotkit_h_t_ng_to_n_di_n_cho_ai_agent.html)
<!DOCTYPE html>
<html lang="vi" class="scroll-smooth">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Composio & CopilotKit — Hạ tầng Toàn diện cho AI Agent</title>
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Google Fonts: Inter & Plus Jakarta Sans -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=Plus+Jakarta+Sans:wght@600;700;800&display=swap" rel="stylesheet" />
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'sans-serif'],
            display: ['Plus Jakarta Sans', 'sans-serif'],
          },
          colors: {
            navyDark: '#0b1120',
            composio: '#38bdf8',
            copilot: '#a78bfa',
          }
        }
      }
    }
  </script>
  <style>
    body {
      background-color: #0b1120;
      color: #e2e8f0;
    }
    .bg-grid {
      background-size: 40px 40px;
      background-image:
        linear-gradient(to right, rgba(148, 163, 184, 0.05) 1px, transparent 1px),
        linear-gradient(to bottom, rgba(148, 163, 184, 0.05) 1px, transparent 1px);
    }
    .glass-card {
      background: rgba(15, 23, 42, 0.72);
      backdrop-filter: blur(14px);
      -webkit-backdrop-filter: blur(14px);
      border: 1px solid rgba(148, 163, 184, 0.14);
    }
    .glow-blue {
      box-shadow: 0 0 48px -12px rgba(56, 189, 248, 0.28);
    }
    .glow-purple {
      box-shadow: 0 0 48px -12px rgba(167, 139, 250, 0.28);
    }
    @keyframes fadeSlideUp {
      from { opacity: 0; transform: translateY(10px); }
      to { opacity: 1; transform: translateY(0); }
    }
    .animate-fade-up {
      animation: fadeSlideUp 0.35s ease-out forwards;
    }
    @keyframes pulseDot {
      0%, 100% { transform: scale(1); opacity: 1; }
      50% { transform: scale(1.35); opacity: 0.65; }
    }
    .pulse-dot {
      animation: pulseDot 1.8s infinite ease-in-out;
    }
  </style>
</head>
<body class="min-h-screen antialiased bg-grid selection:bg-sky-500/30 selection:text-sky-200">

  <!-- Header -->
  <header class="sticky top-0 z-50 border-b border-slate-800/80 bg-[#0b1120]/85 backdrop-blur-md">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between">
      <a href="#" class="flex items-center gap-2.5">
        <div class="flex items-center -space-x-1.5">
          <span class="w-3.5 h-3.5 rounded-full bg-sky-400 ring-2 ring-[#0b1120]"></span>
          <span class="w-3.5 h-3.5 rounded-full bg-violet-400 ring-2 ring-[#0b1120]"></span>
        </div>
        <span class="font-display font-bold text-white text-base sm:text-lg tracking-tight">
          Composio <span class="text-slate-500">&amp;</span> CopilotKit
        </span>
      </a>

      <nav class="hidden md:flex items-center gap-2 text-sm font-medium text-slate-300">
        <a href="#kien-truc" class="px-3 py-2 rounded-lg hover:text-white hover:bg-slate-800/60 transition">2 Lớp kiến trúc</a>
        <a href="#so-sanh" class="px-3 py-2 rounded-lg hover:text-white hover:bg-slate-800/60 transition">So sánh</a>
        <a href="#mo-phong" class="ml-2 px-4 py-2 rounded-lg bg-gradient-to-r from-sky-500 to-violet-600 text-white font-semibold hover:opacity-95 transition shadow-lg shadow-violet-900/30">
          Mô phỏng luồng
        </a>
      </nav>

      <a href="#mo-phong" class="md:hidden px-3.5 py-1.5 rounded-lg bg-gradient-to-r from-sky-500 to-violet-600 text-white text-xs font-semibold">
        Mô phỏng
      </a>
    </div>
  </header>

  <main>
    <!-- 1. HERO SECTION -->
    <section class="relative overflow-hidden pt-16 pb-20 sm:pt-24 sm:pb-28">
      <!-- Background ambient glows -->
      <div class="pointer-events-none absolute -top-10 left-1/4 w-72 h-72 sm:w-[26rem] sm:h-[26rem] bg-sky-500/15 rounded-full blur-3xl"></div>
      <div class="pointer-events-none absolute bottom-0 right-1/4 w-72 h-72 sm:w-[26rem] sm:h-[26rem] bg-violet-600/15 rounded-full blur-3xl"></div>

      <div class="relative max-w-5xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
        <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-slate-800/80 border border-slate-700/80 text-xs sm:text-sm font-medium text-slate-300 mb-6">
          <span class="w-2 h-2 rounded-full bg-emerald-400 pulse-dot"></span>
          <span>Bộ đôi hạ tầng cốt lõi cho AI Agent hiện đại</span>
        </div>

        <h1 class="font-display font-extrabold text-3xl sm:text-5xl lg:text-6xl text-white tracking-tight leading-tight">
          <span class="text-transparent bg-clip-text bg-gradient-to-r from-sky-400 via-blue-400 to-violet-400">
            Composio &amp; CopilotKit
          </span>
          <span class="block mt-2 text-2xl sm:text-4xl lg:text-5xl text-slate-100">
            Hạ tầng Toàn diện cho AI Agent
          </span>
        </h1>

        <p class="mt-6 max-w-3xl mx-auto text-base sm:text-lg text-slate-300 leading-relaxed">
          <strong class="text-sky-300">Composio</strong> là <strong class="text-white">đôi tay thực thi hành động Backend</strong> kết nối hàng nghìn dịch vụ bên ngoài, còn
          <strong class="text-violet-300">CopilotKit</strong> là <strong class="text-white">giao diện tương tác Frontend</strong> giúp người dùng và AI làm việc trực tiếp cùng nhau.
        </p>

        <div class="mt-10 flex flex-wrap items-center justify-center gap-3 sm:gap-4">
          <a href="#mo-phong" class="px-7 py-3.5 rounded-xl bg-gradient-to-r from-sky-500 to-violet-600 text-white font-semibold text-sm sm:text-base hover:opacity-95 transition shadow-xl shadow-sky-950/50 inline-flex items-center gap-2">
            <span>Khám phá mô phỏng 5 bước</span>
            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M19 14l-7 7m0 0l-7-7m7 7V3" />
            </svg>
          </a>
          <a href="#kien-truc" class="px-6 py-3.5 rounded-xl bg-slate-800/80 border border-slate-700 text-slate-200 font-semibold text-sm sm:text-base hover:bg-slate-700/80 transition">
            Xem 2 lớp kiến trúc
          </a>
        </div>
      </div>
    </section>

    <!-- 2. PHÂN TÍCH CHI TIẾT 2 LỚP KIẾN TRÚC (2 THẺ LỚN SONG SONG) -->
    <section id="kien-truc" class="py-16 sm:py-24 border-t border-slate-800/70">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="text-center max-w-3xl mx-auto mb-12">
          <span class="inline-block px-3 py-1 rounded-full bg-slate-800 border border-slate-700 text-xs font-semibold uppercase tracking-wider text-slate-300 mb-3">
            Kiến trúc cốt lõi
          </span>
          <h2 class="font-display font-bold text-2xl sm:text-4xl text-white tracking-tight">
            Phân tích chi tiết 2 lớp kiến trúc
          </h2>
          <p class="mt-3 text-sm sm:text-base text-slate-400">
            Hai mảnh ghép chuyên biệt giúp bạn xây dựng AI Agent hoàn chỉnh từ giao diện người dùng đến thực thi tác vụ thực tế.
          </p>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-2 gap-6 lg:gap-8">
          <!-- Thẻ lớn 1: Composio -->
          <div class="glass-card rounded-3xl p-6 sm:p-8 glow-blue border-sky-500/25 flex flex-col justify-between">
            <div>
              <div class="flex items-center justify-between gap-3 mb-5">
                <span class="px-3 py-1 rounded-full bg-sky-500/15 border border-sky-500/30 text-sky-300 text-xs font-bold uppercase tracking-wider">
                  Backend • Action &amp; Integration Layer
                </span>
                <div class="w-10 h-10 rounded-xl bg-sky-500/15 border border-sky-500/30 flex items-center justify-center text-sky-400">
                  <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M13 10V3L4 14h7v7l9-11h-7z" />
                  </svg>
                </div>
              </div>

              <h3 class="font-display font-extrabold text-2xl sm:text-3xl text-white">Composio</h3>
              <p class="mt-2 text-sm sm:text-base text-slate-300 leading-relaxed">
                Lớp kết nối hành động giúp AI Agent đọc/ghi dữ liệu và thực thi tác vụ thực tế trên các phần mềm bên ngoài.
              </p>

              <ul class="mt-6 space-y-4">
                <li class="flex items-start gap-3">
                  <span class="mt-1 w-5 h-5 rounded-full bg-sky-500/20 text-sky-300 flex items-center justify-center text-xs font-bold shrink-0">✓</span>
                  <div class="text-sm text-slate-300 leading-relaxed">
                    <strong class="text-white">Kho 2.000+ ứng dụng &amp; 50.000+ công cụ:</strong> Tối ưu sẵn định dạng chuẩn Function Calling cho LLM (Gmail, Slack, GitHub, Jira, Notion...).
                  </div>
                </li>
                <li class="flex items-start gap-3">
                  <span class="mt-1 w-5 h-5 rounded-full bg-sky-500/20 text-sky-300 flex items-center justify-center text-xs font-bold shrink-0">✓</span>
                  <div class="text-sm text-slate-300 leading-relaxed">
                    <strong class="text-white">Managed Authentication:</strong> Tự động xử lý toàn bộ luồng <span class="text-sky-300 font-medium">OAuth 2.0</span>, lưu trữ mã hóa và tự động <span class="text-sky-300 font-medium">token refresh</span> cho từng người dùng.
                  </div>
                </li>
                <li class="flex items-start gap-3">
                  <span class="mt-1 w-5 h-5 rounded-full bg-sky-500/20 text-sky-300 flex items-center justify-center text-xs font-bold shrink-0">✓</span>
                  <div class="text-sm text-slate-300 leading-relaxed">
                    <strong class="text-white">Triggers tự động:</strong> Kích hoạt AI Agent chạy ngầm theo sự kiện thời gian thực (có email mới, PR mới trên GitHub...).
                  </div>
                </li>
                <li class="flex items-start gap-3">
                  <span class="mt-1 w-5 h-5 rounded-full bg-sky-500/20 text-sky-300 flex items-center justify-center text-xs font-bold shrink-0">✓</span>
                  <div class="text-sm text-slate-300 leading-relaxed">
                    <strong class="text-white">Bảo mật Firewall &amp; hỗ trợ MCP:</strong> Tích hợp Firewall chống <span class="text-sky-300 font-medium">prompt injection</span> và hỗ trợ chuẩn Model Context Protocol (MCP).
                  </div>
                </li>
              </ul>
            </div>

            <div class="mt-8 pt-5 border-t border-slate-800/80 flex flex-wrap items-center gap-2">
              <span class="text-xs font-semibold text-slate-400 mr-1">Tương thích:</span>
              <span class="px-2.5 py-1 rounded-lg bg-sky-950/60 border border-sky-500/30 text-xs font-medium text-sky-300">Python SDK</span>
              <span class="px-2.5 py-1 rounded-lg bg-sky-950/60 border border-sky-500/30 text-xs font-medium text-sky-300">TypeScript SDK</span>
              <span class="px-2.5 py-1 rounded-lg bg-slate-800 border border-slate-700 text-xs font-medium text-slate-300">MCP Server</span>
            </div>
          </div>

          <!-- Thẻ lớn 2: CopilotKit -->
          <div class="glass-card rounded-3xl p-6 sm:p-8 glow-purple border-violet-500/25 flex flex-col justify-between">
            <div>
              <div class="flex items-center justify-between gap-3 mb-5">
                <span class="px-3 py-1 rounded-full bg-violet-500/15 border border-violet-500/30 text-violet-300 text-xs font-bold uppercase tracking-wider">
                  Frontend • Generative UI Stack
                </span>
                <div class="w-10 h-10 rounded-xl bg-violet-500/15 border border-violet-500/30 flex items-center justify-center text-violet-400">
                  <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M4 5a1 1 0 011-1h14a1 1 0 011 1v2a1 1 0 01-1 1H5a1 1 0 01-1-1V5zM4 13a1 1 0 011-1h6a1 1 0 011 1v6a1 1 0 01-1 1H5a1 1 0 01-1-1v-6zM16 13a1 1 0 011-1h2a1 1 0 011 1v6a1 1 0 01-1 1h-2a1 1 0 01-1-1v-6z" />
                  </svg>
                </div>
              </div>

              <h3 class="font-display font-extrabold text-2xl sm:text-3xl text-white">CopilotKit</h3>
              <p class="mt-2 text-sm sm:text-base text-slate-300 leading-relaxed">
                Lớp giao diện tương tác nhúng trực tiếp AI Agent vào sản phẩm để người dùng và AI cộng tác trên cùng một màn hình.
              </p>

              <ul class="mt-6 space-y-4">
                <li class="flex items-start gap-3">
                  <span class="mt-1 w-5 h-5 rounded-full bg-violet-500/20 text-violet-300 flex items-center justify-center text-xs font-bold shrink-0">✓</span>
                  <div class="text-sm text-slate-300 leading-relaxed">
                    <strong class="text-white">Generative UI:</strong> AI tự động render <span class="text-violet-300 font-medium">biểu đồ, bảng, form</span> tương tác trực tiếp ngay trong luồng chat hoặc màn hình ứng dụng.
                  </div>
                </li>
                <li class="flex items-start gap-3">
                  <span class="mt-1 w-5 h-5 rounded-full bg-violet-500/20 text-violet-300 flex items-center justify-center text-xs font-bold shrink-0">✓</span>
                  <div class="text-sm text-slate-300 leading-relaxed">
                    <strong class="text-white">Shared State &amp; Context:</strong> Đồng bộ ngữ cảnh màn hình hai chiều giúp AI "nhìn thấy" dữ liệu người dùng đang mở và thao tác trực tiếp trên UI.
                  </div>
                </li>
                <li class="flex items-start gap-3">
                  <span class="mt-1 w-5 h-5 rounded-full bg-violet-500/20 text-violet-300 flex items-center justify-center text-xs font-bold shrink-0">✓</span>
                  <div class="text-sm text-slate-300 leading-relaxed">
                    <strong class="text-white">Human-in-the-Loop:</strong> Tạm dừng quy trình để <span class="text-violet-300 font-medium">con người kiểm duyệt</span> và bấm xác nhận trước khi thực thi hành động quan trọng.
                  </div>
                </li>
                <li class="flex items-start gap-3">
                  <span class="mt-1 w-5 h-5 rounded-full bg-violet-500/20 text-violet-300 flex items-center justify-center text-xs font-bold shrink-0">✓</span>
                  <div class="text-sm text-slate-300 leading-relaxed">
                    <strong class="text-white">Giao thức AG-UI:</strong> Chuẩn kết nối thời gian thực giữa Backend Agent (<span class="text-white">LangGraph, CrewAI, PydanticAI</span>) và Frontend (<span class="text-white">React, Vue, Angular</span>).
                  </div>
                </li>
              </ul>
            </div>

            <div class="mt-8 pt-5 border-t border-slate-800/80 flex flex-wrap items-center gap-2">
              <span class="text-xs font-semibold text-slate-400 mr-1">Hệ sinh thái:</span>
              <span class="px-2.5 py-1 rounded-lg bg-violet-950/60 border border-violet-500/30 text-xs font-medium text-violet-300">AG-UI Protocol</span>
              <span class="px-2.5 py-1 rounded-lg bg-slate-800 border border-slate-700 text-xs font-medium text-slate-300">React / Vue / Angular</span>
              <span class="px-2.5 py-1 rounded-lg bg-slate-800 border border-slate-700 text-xs font-medium text-slate-300">Open-source (MIT)</span>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- 3. BẢNG SO SÁNH TRỰC QUAN -->
    <section id="so-sanh" class="py-16 sm:py-24 border-t border-slate-800/70">
      <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="text-center max-w-2xl mx-auto mb-10">
          <span class="inline-block px-3 py-1 rounded-full bg-slate-800 border border-slate-700 text-xs font-semibold uppercase tracking-wider text-slate-300 mb-3">
            Đối chiếu nhanh
          </span>
          <h2 class="font-display font-bold text-2xl sm:text-4xl text-white tracking-tight">
            Bảng so sánh Composio &amp; CopilotKit
          </h2>
        </div>

        <div class="glass-card rounded-2xl overflow-hidden shadow-2xl">
          <div class="overflow-x-auto">
            <table class="w-full text-left border-collapse">
              <thead>
                <tr class="border-b border-slate-700/80 bg-slate-900/75">
                  <th class="py-4 px-5 text-xs sm:text-sm font-semibold uppercase tracking-wider text-slate-400 w-1/4">Tiêu chí</th>
                  <th class="py-4 px-5 text-sm sm:text-base font-display font-bold text-sky-400 w-[37.5%]">Composio</th>
                  <th class="py-4 px-5 text-sm sm:text-base font-display font-bold text-violet-400 w-[37.5%]">CopilotKit</th>
                </tr>
              </thead>
              <tbody class="divide-y divide-slate-800/80 text-sm sm:text-base">
                <tr class="hover:bg-slate-800/30 transition">
                  <td class="py-4 px-5 font-semibold text-white">Vị trí kiến trúc</td>
                  <td class="py-4 px-5 text-slate-200"><strong class="text-sky-300">Backend / Tooling</strong> (Kết nối dịch vụ ngoài)</td>
                  <td class="py-4 px-5 text-slate-200"><strong class="text-violet-300">Frontend / UX</strong> (Tương tác người dùng cuối)</td>
                </tr>
                <tr class="hover:bg-slate-800/30 transition">
                  <td class="py-4 px-5 font-semibold text-white">Bài toán giải quyết</td>
                  <td class="py-4 px-5 text-slate-300">Xác thực OAuth 2.0, gọi API ngoài, Triggers tự động, Firewall &amp; MCP</td>
                  <td class="py-4 px-5 text-slate-300">Generative UI, đồng bộ ngữ cảnh (Shared State), Human-in-the-Loop</td>
                </tr>
                <tr class="hover:bg-slate-800/30 transition">
                  <td class="py-4 px-5 font-semibold text-white">Công nghệ chính</td>
                  <td class="py-4 px-5 text-slate-300">Python SDK, TypeScript SDK, MCP Server</td>
                  <td class="py-4 px-5 text-slate-300">React/Vue/Angular UI components, AG-UI Protocol, Runtime SDK</td>
                </tr>
                <tr class="hover:bg-slate-800/30 transition">
                  <td class="py-4 px-5 font-semibold text-white">Mô hình phát hành</td>
                  <td class="py-4 px-5 text-slate-300">SaaS / Usage-based (hỗ trợ BYOC/Self-host)</td>
                  <td class="py-4 px-5 text-slate-300">Open-source (MIT) + Bản Enterprise/Cloud</td>
                </tr>
              </tbody>
            </table>
          </div>
        </div>
      </div>
    </section>

    <!-- 4. TRÌNH MÔ PHỎNG LUỒNG PHỐI HỢP 5 BƯỚC -->
    <section id="mo-phong" class="py-16 sm:py-24 border-t border-slate-800/70">
      <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex flex-col sm:flex-row sm:items-end justify-between gap-4 mb-8">
          <div>
            <span class="inline-block px-3 py-1 rounded-full bg-emerald-500/10 border border-emerald-500/30 text-emerald-300 text-xs font-semibold uppercase tracking-wider mb-3">
              Interactive Workflow Simulator
            </span>
            <h2 class="font-display font-bold text-2xl sm:text-4xl text-white tracking-tight">
              Mô phỏng luồng phối hợp 5 bước
            </h2>
            <p class="mt-2 text-sm sm:text-base text-slate-400">
              Trải nghiệm thực tế cách CopilotKit và Composio phối hợp từ lúc người dùng nhập lệnh đến khi hoàn tất tác vụ.
            </p>
          </div>

          <button onclick="resetSim()" class="self-start sm:self-auto px-4 py-2.5 rounded-xl bg-slate-800 border border-slate-700 text-slate-200 text-sm font-medium hover:bg-slate-700 transition inline-flex items-center gap-2">
            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M4 4v5h.582m15.356 2A8.001 8.001 0 004.582 9m0 0H9m11 11v-5h-.581m0 0a8.003 8.003 0 01-15.357-2m15.357 2H15" />
            </svg>
            <span>Chạy lại mô phỏng</span>
          </button>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-start">
          <!-- Stepper navigation -->
          <div class="lg:col-span-5 flex flex-col gap-3" id="step-list">
            <!-- JS renders step buttons -->
          </div>

          <!-- Interactive Stage -->
          <div class="lg:col-span-7 glass-card rounded-2xl p-5 sm:p-7 min-h-[360px] flex flex-col justify-between relative overflow-hidden">
            <div>
              <div class="flex items-center justify-between gap-2 pb-4 border-b border-slate-800">
                <div class="flex items-center gap-2">
                  <span id="stage-badge" class="px-2.5 py-1 rounded-md text-xs font-bold uppercase tracking-wider bg-violet-500/20 text-violet-300 border border-violet-500/30">
                    Bước 1 / 5
                  </span>
                  <span id="stage-layer" class="text-xs font-medium text-slate-400">CopilotKit • Frontend</span>
                </div>
                <div class="flex items-center gap-1.5">
                  <span class="w-2.5 h-2.5 rounded-full bg-rose-500/70"></span>
                  <span class="w-2.5 h-2.5 rounded-full bg-amber-500/70"></span>
                  <span class="w-2.5 h-2.5 rounded-full bg-emerald-500/70"></span>
                </div>
              </div>

              <div id="stage-content" class="mt-6 animate-fade-up">
                <!-- JS renders active step content -->
              </div>
            </div>

            <div class="mt-6 pt-4 border-t border-slate-800 flex items-center justify-between">
              <button id="btn-prev" onclick="prevStep()" class="px-4 py-2 rounded-lg bg-slate-800 text-slate-300 text-sm font-medium hover:bg-slate-700 disabled:opacity-40 disabled:cursor-not-allowed transition">
                ← Bước trước
              </button>
              <button id="btn-next" onclick="nextStep()" class="px-4 py-2 rounded-lg bg-gradient-to-r from-sky-500 to-violet-600 text-white text-sm font-semibold hover:opacity-95 disabled:opacity-40 disabled:cursor-not-allowed transition">
                Bước tiếp →
              </button>
            </div>
          </div>
        </div>
      </div>
    </section>
  </main>

  <footer class="border-t border-slate-800/80 py-8 text-center text-xs sm:text-sm text-slate-500">
    <div class="max-w-7xl mx-auto px-4">
      Thiết kế minh họa kiến trúc <span class="text-sky-400 font-medium">Composio</span> &amp; <span class="text-violet-400 font-medium">CopilotKit</span> — Hạ tầng Toàn diện cho AI Agent.
    </div>
  </footer>

  <script>
    const steps = [
      {
        num: 1,
        shortTitle: "Người dùng nhập lệnh qua CopilotKit",
        layer: "CopilotKit • Frontend",
        badgeClass: "bg-violet-500/20 text-violet-300 border-violet-500/30",
        ringClass: "border-violet-500/60 bg-violet-950/30",
        html: `
          <div class="space-y-4">
            <h3 class="font-display font-bold text-xl text-white">Bước 1: Người dùng nhập lệnh</h3>
            <p class="text-sm text-slate-300 leading-relaxed">
              Trên giao diện web tích hợp <strong>CopilotKit</strong>, người dùng gõ yêu cầu bằng ngôn ngữ tự nhiên:
            </p>
            <div class="rounded-xl bg-slate-900/90 border border-violet-500/30 p-4 flex items-start gap-3">
              <div class="w-8 h-8 rounded-full bg-violet-500/20 text-violet-300 flex items-center justify-center font-bold text-xs shrink-0">U</div>
              <div class="text-sm sm:text-base text-white font-medium">
                "Lên lịch họp với khách hàng A vào chiều mai và tạo ticket trên Jira"
              </div>
            </div>
            <p class="text-xs text-slate-400">
              Nhấn <strong>Bước tiếp →</strong> để xem CopilotKit gửi ngữ cảnh xuống backend.
            </p>
          </div>
        `
      },
      {
        num: 2,
        shortTitle: "CopilotKit gửi ngữ cảnh xuống AI Agent",
        layer: "AG-UI Protocol • Shared State",
        badgeClass: "bg-blue-500/20 text-blue-300 border-blue-500/30",
        ringClass: "border-blue-500/60 bg-blue-950/30",
        html: `
          <div class="space-y-4">
            <h3 class="font-display font-bold text-xl text-white">Bước 2: Gửi ngữ cảnh xuống AI Agent</h3>
            <p class="text-sm text-slate-300 leading-relaxed">
              CopilotKit đóng gói câu lệnh cùng <strong>ngữ cảnh màn hình hiện tại (Shared State)</strong> và gửi qua giao thức <strong>AG-UI</strong> tới Backend Agent (LangGraph / CrewAI / PydanticAI).
            </p>
            <div class="rounded-xl bg-slate-900/95 border border-slate-700/80 p-4 font-mono text-xs text-sky-200 overflow-x-auto leading-relaxed">
              <div class="text-slate-500">// Payload truyền qua giao thức AG-UI</div>
              <div>{</div>
              <div class="pl-4">"prompt": <span class="text-emerald-300">"Lên lịch họp với khách hàng A vào chiều mai và tạo ticket trên Jira"</span>,</div>
              <div class="pl-4">"context": { "customer": <span class="text-sky-300">"Khách hàng A"</span>, "project": <span class="text-sky-300">"CRM-2026"</span> },</div>
              <div class="pl-4">"target_agent": <span class="text-violet-300">"LangGraph_Orchestrator"</span></div>
              <div>}</div>
            </div>
          </div>
        `
      },
      {
        num: 3,
        shortTitle: "AI Agent gọi Composio kiểm tra lịch & Jira",
        layer: "Composio • Backend / Tools",
        badgeClass: "bg-sky-500/20 text-sky-300 border-sky-500/30",
        ringClass: "border-sky-500/60 bg-sky-950/30",
        html: `
          <div class="space-y-4">
            <h3 class="font-display font-bold text-xl text-white">Bước 3: Composio kiểm tra Google Calendar &amp; Jira</h3>
            <p class="text-sm text-slate-300 leading-relaxed">
              AI Agent gọi <strong>Composio</strong> (đã xác thực OAuth 2.0 tự động) để kiểm tra lịch trống trên Google Calendar và kết nối sẵn tới dự án Jira của người dùng.
            </p>
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
              <div class="rounded-xl bg-slate-900/90 border border-sky-500/30 p-4">
                <div class="flex items-center justify-between text-xs mb-1.5">
                  <span class="font-semibold text-white">Google Calendar</span>
                  <span class="px-2 py-0.5 rounded bg-emerald-500/15 text-emerald-300 font-semibold">OAuth OK</span>
                </div>
                <div class="text-xs text-slate-300">Khung giờ trống chiều mai: <strong class="text-sky-300">14:00 – 15:00</strong></div>
              </div>
              <div class="rounded-xl bg-slate-900/90 border border-sky-500/30 p-4">
                <div class="flex items-center justify-between text-xs mb-1.5">
                  <span class="font-semibold text-white">Jira Software</span>
                  <span class="px-2 py-0.5 rounded bg-emerald-500/15 text-emerald-300 font-semibold">Connected</span>
                </div>
                <div class="text-xs text-slate-300">Dự án sẵn sàng: <strong class="text-sky-300">CRM-2026</strong></div>
              </div>
            </div>
          </div>
        `
      },
      {
        num: 4,
        shortTitle: "CopilotKit hiển thị thẻ xác nhận (Duyệt & Thực thi)",
        layer: "CopilotKit • Human-in-the-Loop",
        badgeClass: "bg-amber-500/20 text-amber-300 border-amber-500/30",
        ringClass: "border-amber-500/60 bg-amber-950/20",
        html: `
          <div class="space-y-4">
            <h3 class="font-display font-bold text-xl text-white">Bước 4: Thẻ xác nhận Generative UI</h3>
            <p class="text-sm text-slate-300 leading-relaxed">
              Trước khi thực thi thật, AI tạm dừng và đẩy tín hiệu qua <strong>CopilotKit</strong> để hiện thẻ xác nhận (Human-in-the-Loop) cho người dùng kiểm duyệt:
            </p>
            <div class="rounded-xl bg-slate-900/95 border border-amber-500/40 p-5 space-y-3 shadow-lg">
              <div class="flex items-center justify-between gap-2">
                <span class="text-xs font-bold uppercase tracking-wider text-amber-300">Xác nhận hành động</span>
                <span class="text-xs text-slate-400">Human-in-the-Loop</span>
              </div>
              <ul class="text-sm text-slate-200 space-y-1.5 list-disc list-inside">
                <li><strong>Google Calendar:</strong> Lên lịch họp với Khách hàng A (14:00 – 15:00 ngày mai)</li>
                <li><strong>Jira:</strong> Tạo ticket theo dõi trong dự án <code class="text-sky-300">CRM-2026</code></li>
              </ul>
              <div class="pt-2 flex flex-wrap items-center gap-3">
                <button onclick="approveAction()" class="px-5 py-2.5 rounded-xl bg-emerald-500 hover:bg-emerald-400 text-slate-950 font-bold text-sm transition shadow-lg shadow-emerald-900/30 inline-flex items-center gap-2">
                  <span>✓</span>
                  <span>Duyệt &amp; Thực thi</span>
                </button>
                <span class="text-xs text-slate-400">Bấm nút để hoàn tất Bước 5</span>
              </div>
            </div>
          </div>
        `
      },
      {
        num: 5,
        shortTitle: "Hoàn tất gọi API tạo lịch & ticket Jira",
        layer: "Composio • Execution Complete",
        badgeClass: "bg-emerald-500/20 text-emerald-300 border-emerald-500/30",
        ringClass: "border-emerald-500/60 bg-emerald-950/30",
        html: `
          <div class="space-y-4">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-emerald-500/15 border border-emerald-500/30 text-emerald-300 text-xs font-semibold">
              ✓ Đã được duyệt &amp; thực thi thành công
            </div>
            <h3 class="font-display font-bold text-xl text-white">Bước 5: Hoàn tất công việc!</h3>
            <p class="text-sm text-slate-300 leading-relaxed">
              Sau khi bạn bấm <strong>Duyệt &amp; Thực thi</strong>, <strong>Composio</strong> đã gọi API an toàn để tạo lịch họp và ticket Jira thành công.
            </p>
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
              <div class="rounded-xl bg-emerald-950/30 border border-emerald-500/40 p-4">
                <div class="text-xs font-bold text-emerald-300 mb-1">✓ Đã tạo lịch Google Calendar</div>
                <div class="text-xs text-slate-300">Cuộc họp với Khách hàng A — 14:00 chiều mai.</div>
              </div>
              <div class="rounded-xl bg-emerald-950/30 border border-emerald-500/40 p-4">
                <div class="text-xs font-bold text-emerald-300 mb-1">✓ Đã tạo Ticket Jira</div>
                <div class="text-xs text-slate-300">Mã ticket: <strong class="text-white">CRM-2026-104</strong></div>
              </div>
            </div>
            <div class="pt-2">
              <button onclick="resetSim()" class="px-5 py-2.5 rounded-xl bg-gradient-to-r from-sky-500 to-violet-600 text-white font-semibold text-sm hover:opacity-95 transition inline-flex items-center gap-2 shadow-lg">
                <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M4 4v5h.582m15.356 2A8.001 8.001 0 004.582 9m0 0H9m11 11v-5h-.581m0 0a8.003 8.003 0 01-15.357-2m15.357 2H15" />
                </svg>
                <span>Chạy lại mô phỏng</span>
              </button>
            </div>
          </div>
        `
      }
    ];

    let currentStep = 0;

    function renderStepList() {
      const container = document.getElementById('step-list');
      container.innerHTML = steps.map((s, idx) => {
        const isActive = idx === currentStep;
        const isDone = idx < currentStep;
        return `
          <button
            onclick="goToStep(${idx})"
            class="w-full text-left rounded-xl p-3.5 border transition flex items-center gap-3.5 ${
              isActive
                ? s.ringClass + ' shadow-lg'
                : 'border-slate-800 bg-slate-900/50 hover:bg-slate-800/60'
            }"
          >
            <div class="w-8 h-8 rounded-full flex items-center justify-center text-xs font-bold shrink-0 ${
              isActive
                ? 'bg-white text-slate-950'
                : isDone
                  ? 'bg-emerald-500/20 text-emerald-300 border border-emerald-500/40'
                  : 'bg-slate-800 text-slate-400 border border-slate-700'
            }">
              ${isDone ? '✓' : s.num}
            </div>
            <div class="min-w-0">
              <div class="text-xs font-medium ${isActive ? 'text-slate-200' : 'text-slate-400'}">Bước ${s.num}</div>
              <div class="text-sm font-semibold ${isActive ? 'text-white' : 'text-slate-300'} truncate">${s.shortTitle}</div>
            </div>
          </button>
        `;
      }).join('');
    }

    function renderStage() {
      const s = steps[currentStep];
      const badge = document.getElementById('stage-badge');
      badge.textContent = `Bước ${s.num} / 5`;
      badge.className = `px-2.5 py-1 rounded-md text-xs font-bold uppercase tracking-wider border ${s.badgeClass}`;
      document.getElementById('stage-layer').textContent = s.layer;

      const content = document.getElementById('stage-content');
      content.classList.remove('animate-fade-up');
      void content.offsetWidth;
      content.innerHTML = s.html;
      content.classList.add('animate-fade-up');

      document.getElementById('btn-prev').disabled = currentStep === 0;
      document.getElementById('btn-next').disabled = currentStep === steps.length - 1;
      renderStepList();
    }

    function goToStep(idx) {
      currentStep = idx;
      renderStage();
    }

    function nextStep() {
      if (currentStep < steps.length - 1) {
        currentStep++;
        renderStage();
      }
    }

    function prevStep() {
      if (currentStep > 0) {
        currentStep--;
        renderStage();
      }
    }

    function approveAction() {
      goToStep(4);
    }

    function resetSim() {
      goToStep(0);
    }

    renderStage();
  </script>
</body>
</html>
