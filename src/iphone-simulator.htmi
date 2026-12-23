

/**
 * NETSCAN-LAB
 * Synthetic iPhone Network Simulator
 * شبیه‌سازی آزمایشگاهی؛ بدون اتصال به شبکه واقعی
 */

export const scenarios = {
  sim_detected_no_service: {
    title: "شناسایی سیم‌کارت بدون آنتن",
    events: [
      { state: "sim_detected", label: "سیم‌کارت شناسایی شد" },
      { state: "searching", label: "جست‌وجوی شبکه" },
      { state: "no_service", label: "بدون سرویس" }
    ]
  },

  service_drops_after_seconds: {
    title: "قطع آنتن پس از چند ثانیه",
    events: [
      { state: "sim_detected", label: "سیم‌کارت شناسایی شد" },
      { state: "lte", label: "اتصال آزمایشی LTE" },
      { state: "no_service", label: "قطع سرویس آزمایشی" }
    ]
  },

  searching: {
    title: "جست‌وجوی شبکه",
    events: [
      { state: "sim_detected", label: "سیم‌کارت شناسایی شد" },
      { state: "searching", label: "در حال جست‌وجو" }
    ]
  },

  sim_works_elsewhere: {
    title: "عملکرد سیم‌کارت در دستگاه دیگر",
    events: [
      { state: "sim_detected", label: "سیم‌کارت شناسایی شد" },
      { state: "external_check", label: "عملکرد در دستگاه دیگر گزارش شد" },
      { state: "diagnostic", label: "بررسی فرضیه‌های عیب‌یابی" }
    ]
  }
};

export function listScenarios() {
  return Object.entries(scenarios).map(([id, item]) => ({
    id,
    title: item.title
  }));
}

export function simulateScenario(id, options = {}) {
  const scenario = scenarios[id];

  if (!scenario) {
    throw new Error("سناریو پیدا نشد: " + id);
  }

  const timestamp =
    options.startedAt || new Date().toISOString();

  return {
    simulator: "NETSCAN-LAB",
    mode: "synthetic",
    device: options.deviceProfile ||
      "iPhone 14 Pro Max",
    scenario: scenario.title,

    events: scenario.events.map((event, index) => ({
      sequence: index + 1,
      timestamp,
      ...event
    })),

    notice:
      "این اطلاعات شبیه‌سازی‌شده هستند و از آیفون یا اپراتور واقعی دریافت نشده‌اند."
  };
}
