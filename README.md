# home-pro-app
Internal app
import { useState, useEffect, useRef } from "react";

// ── Brand colors pulled from logo ──────────────────────────────────────────
const C = {
  red: "#C8202D",
  redDark: "#9E1820",
  black: "#0D0D0D",
  charcoal: "#1A1A1A",
  steel: "#6B7280",
  steelLight: "#9CA3AF",
  steelDim: "#374151",
  white: "#F9F9F9",
  surface: "#141414",
  card: "#1E1E1E",
  border: "#2A2A2A",
  success: "#22C55E",
  warning: "#F59E0B",
};

// ── Official Advantage Home Pros Logo (exact SVG from brand file) ──────────
const AdvantageLogo = ({ height = 38 }) => (
  <svg height={height} viewBox="0 0 902 282.28" xmlns="http://www.w3.org/2000/svg" style={{ display:"block" }}>
    <g>
      <path fill="#ce0e2d" d="m316.45,177.54l14.73,25.51h-50.58l14.73-25.51h21.13Zm-10.57-42.03l38.99,67.53h32.7l-71.69-124.17-71.69,124.17h32.7l38.99-67.53Z"/>
      <g>
        <polygon fill="#b5b8ba" points="190.9 119.82 168.12 96.99 78.88 96.99 121.05 119.82 190.9 119.82"/>
        <polygon fill="#8c8f92" points="240.07 150.4 217.65 127.58 135.17 127.58 177.34 150.4 240.07 150.4"/>
        <polygon fill="#6e6f72" points="246.56 157.92 191.46 157.92 233.5 180.67 246.56 157.92"/>
        <polygon fill="#b5b8ba" points="179.12 96.99 201.54 119.82 220.89 119.82 250.91 150.4 281.69 96.99 179.12 96.99"/>
      </g>
    </g>
    <g>
      <g>
        <path fill="#ce0e2d" d="m417.09,92.23h-30.18l-4.87,12.07h11.69l-12.85,52.93h14.76l3.18-15.04h16.12l3.18,15.04h14.77l-15.79-65Zm-15.72,37.89l4.02-19.04.65-5.85c.06-.56.34-.84.84-.84s.77.28.84.84l.65,5.85,4.02,19.04h-11.02Z"/>
        <path fill="#ce0e2d" d="m481.92,113.59c-.56-6.56-2.97-11.76-7.24-15.6-4.27-3.84-10.46-5.76-18.57-5.76h-18.94v65h18.94c8.11,0,14.31-1.92,18.62-5.76,4.3-3.84,6.7-9.04,7.2-15.6.12-1.67.23-3.5.33-5.48.09-1.98.14-3.87.14-5.66s-.05-3.68-.14-5.66c-.09-1.98-.2-3.81-.33-5.48Zm-13.33,15.55c-.03,1.33-.14,2.93-.32,4.78-.31,3.16-1.41,5.82-3.3,7.99-1.89,2.17-4.84,3.25-8.87,3.25h-4.09v-40.86h4.09c4.02,0,7,1.08,8.91,3.25,1.92,2.17,3,4.83,3.25,7.99.19,1.92.29,3.53.32,4.83.03,1.3.05,2.76.05,4.36s-.02,3.08-.05,4.41Z"/>
        <path fill="#ce0e2d" d="m517.02,92.23l-8.36,43.92-.65,8.36c-.06.56-.32.84-.79.84s-.73-.28-.79-.84l-.56-8.36-7.99-43.92h-14.67l14.12,65h19.78l11.8-52.93h10.61l-12.85,52.93h14.77l3.18-15.04h16.12l3.18,15.04h14.77l-15.79-65h-45.86Zm30.14,37.89l4.02-19.04.65-5.85c.06-.56.34-.84.84-.84s.77.28.84.84l.65,5.85,4.02,19.04h-11.02Z"/>
        <path fill="#ce0e2d" d="m615.45,119.16l1.39,8.17c.12.43-.02.74-.42.93-.4.19-.76.06-1.07-.37l-20.34-35.66h-12.07v65h13.93v-26.93l-1.3-8.17c-.06-.49.11-.84.51-1.02.4-.19.73-.03.98.46l20.24,35.66h12.07v-65h-13.93v26.93Z"/>
        <polygon fill="#ce0e2d" points="677.31 92.23 633.66 92.23 633.66 105.23 648.05 105.23 648.05 157.24 662.91 157.24 662.91 105.23 677.31 105.23 677.31 92.23"/>
        <path fill="#ce0e2d" d="m682.58,92.23v12.07h6.82l-12.85,52.93h14.76l3.18-15.04h16.12l3.18,15.04h14.77l-15.79-65h-30.18Zm14.46,37.89l4.02-19.04.65-5.85c.06-.56.34-.84.84-.84s.77.28.84.84l.65,5.85,4.02,19.04h-11.02Z"/>
        <path fill="#ce0e2d" d="m754.63,131.24h6.31v13.19c-1.18.25-2.41.43-3.71.56-1.3.12-2.6.19-3.9.19-2.91-.06-5.22-.87-6.92-2.41-1.7-1.55-2.68-3.84-2.92-6.87-.13-2.17-.23-4.1-.33-5.8-.09-1.7-.14-3.48-.14-5.34s.05-3.62.14-5.29c.09-1.67.2-3.34.33-5.01.31-3.28,1.38-5.82,3.2-7.61,1.83-1.79,4.72-2.69,8.68-2.69,2.54,0,4.97.28,7.29.84,2.32.56,4.44,1.7,6.36,3.44l4.55-11.61c-5.08-3.78-11.14-5.66-18.2-5.66s-13.03,1.78-17.55,5.34c-4.52,3.56-7.18,8.78-7.99,15.65-.19,1.8-.32,3.85-.42,6.18-.09,2.32-.14,4.47-.14,6.45s.06,4.06.19,6.41c.12,2.35.25,4.43.37,6.22.56,6.81,2.93,12,7.1,15.55,4.18,3.56,9.95,5.31,17.32,5.25,4.46-.12,8.22-.65,11.28-1.58,3.06-.93,5.56-2.07,7.48-3.44v-21.92h5.76v-13h-24.14v13Z"/>
        <polygon fill="#ce0e2d" points="796.66 144.24 796.66 130.77 813.43 130.77 809.01 118.7 796.66 118.7 796.66 105.23 818.26 105.23 823.12 92.23 783.19 92.23 783.19 157.24 823.12 157.24 818.26 144.24 796.66 144.24"/>
      </g>
      <g>
        <path fill="#231f20" d="m407.32,203.05v-30.76h7.06v12.29h11.09v-12.29h7.06v30.76h-7.06v-12.47h-11.09v12.47h-7.06Z"/>
        <path fill="#231f20" d="m461.39,203.4c-2.53,0-4.62-.15-6.26-.45-1.64-.3-2.93-.8-3.87-1.52-.94-.72-1.62-1.68-2.03-2.88-.42-1.21-.69-2.7-.81-4.49-.12-1.79-.18-3.92-.18-6.39s.06-4.6.18-6.39c.12-1.79.39-3.29.81-4.49.42-1.21,1.09-2.17,2.03-2.88.94-.72,2.23-1.22,3.87-1.52,1.64-.3,3.72-.45,6.26-.45s4.62.15,6.26.45c1.64.3,2.93.8,3.87,1.52.94.72,1.62,1.68,2.06,2.88.43,1.21.71,2.7.83,4.49.12,1.79.18,3.92.18,6.39s-.06,4.6-.18,6.39c-.12,1.79-.4,3.29-.83,4.49-.43,1.21-1.12,2.17-2.06,2.88s-2.23,1.22-3.87,1.52c-1.64.3-3.73.45-6.26.45Zm0-5.59c1.19,0,2.16-.04,2.91-.11.74-.07,1.33-.27,1.77-.58s.75-.83.96-1.56c.21-.73.34-1.73.38-3,.04-1.27.07-2.9.07-4.89s-.02-3.63-.07-4.9c-.04-1.27-.17-2.26-.38-3-.21-.73-.53-1.25-.96-1.56s-1.02-.51-1.77-.58c-.75-.07-1.71-.11-2.91-.11s-2.12.04-2.86.11c-.75.07-1.34.27-1.79.58s-.77.83-.96,1.56c-.19.73-.31,1.73-.36,3s-.07,2.9-.07,4.9.02,3.63.07,4.89c.04,1.27.16,2.27.36,3,.19.73.51,1.25.96,1.56s1.04.51,1.79.58c.74.07,1.7.11,2.86.11Z"/>
        <path fill="#231f20" d="m490.27,203.05v-30.76h9.66l6.88,19.31h.27l6.88-19.31h9.66v30.76h-6.79v-20.7h-.27l-7.33,20.7h-4.83l-7.29-20.7h-.27v20.7h-6.57Z"/>
        <path fill="#231f20" d="m539.77,203.05v-30.76h21.28v5.59h-14.22v6.88h12.11v5.5h-12.11v7.2h14.22v5.59h-21.28Z"/>
        <path fill="#231f20" d="m593.64,203.05v-30.76h14.48c1.97,0,3.56.24,4.78.72,1.22.48,2.15,1.15,2.79,2.01.64.86,1.08,1.94,1.32,3.22.24,1.28.36,2.73.36,4.34,0,1.49-.11,2.86-.34,4.11-.22,1.25-.66,2.34-1.3,3.26-.64.92-1.58,1.63-2.82,2.12-1.24.49-2.88.74-4.94.74h-7.29v10.24h-7.06Zm7.06-15.74h4.56c1.16,0,2.09-.06,2.77-.18.68-.12,1.19-.35,1.52-.69.33-.34.54-.82.65-1.43.1-.61.16-1.42.16-2.44s-.04-1.83-.13-2.46c-.09-.63-.31-1.1-.65-1.43-.34-.33-.83-.55-1.47-.67-.64-.12-1.54-.18-2.71-.18h-4.69v9.48Z"/>
        <path fill="#231f20" d="m632.61,203.05v-30.76h14.98c1.97,0,3.57.22,4.81.67,1.24.45,2.17,1.1,2.79,1.94.63.85,1.05,1.88,1.27,3.08.22,1.21.34,2.59.34,4.13,0,1.1-.1,2.25-.29,3.44-.19,1.19-.59,2.28-1.18,3.26-.6.98-1.5,1.73-2.73,2.24l4.78,11.98h-7.38l-4.51-12.34,1.74.98c-.24.12-.49.19-.76.2-.27.02-.61.02-1.03.02h-5.77v11.13h-7.06Zm7.06-16.54h5.1c1.16,0,2.07-.06,2.73-.18.65-.12,1.15-.34,1.47-.67.33-.33.54-.77.63-1.34.09-.57.13-1.28.13-2.15s-.04-1.62-.13-2.17c-.09-.55-.28-.99-.58-1.32-.3-.33-.78-.55-1.45-.67-.67-.12-1.59-.18-2.75-.18h-5.14v8.67Z"/>
        <path fill="#231f20" d="m685.16,203.4c-2.53,0-4.62-.15-6.26-.45-1.64-.3-2.93-.8-3.87-1.52-.94-.72-1.62-1.68-2.03-2.88-.42-1.21-.69-2.7-.81-4.49-.12-1.79-.18-3.92-.18-6.39s.06-4.6.18-6.39c.12-1.79.39-3.29.81-4.49.42-1.21,1.09-2.17,2.03-2.88.94-.72,2.23-1.22,3.87-1.52,1.64-.3,3.72-.45,6.26-.45s4.62.15,6.26.45c1.64.3,2.93.8,3.87,1.52s1.62,1.68,2.06,2.88c.43,1.21.71,2.7.83,4.49.12,1.79.18,3.92.18,6.39s-.06,4.6-.18,6.39c-.12,1.79-.4,3.29-.83,4.49-.43,1.21-1.12,2.17-2.06,2.88-.94.72-2.23,1.22-3.87,1.52-1.64.3-3.73.45-6.26.45Zm0-5.59c1.19,0,2.16-.04,2.91-.11.74-.07,1.33-.27,1.77-.58s.75-.83.96-1.56c.21-.73.34-1.73.38-3,.04-1.27.07-2.9.07-4.89s-.02-3.63-.07-4.9c-.04-1.27-.17-2.26-.38-3-.21-.73-.53-1.25-.96-1.56s-1.02-.51-1.77-.58c-.75-.07-1.71-.11-2.91-.11s-2.12.04-2.86.11c-.75.07-1.34.27-1.79.58s-.77.83-.96,1.56c-.19.73-.31,1.73-.36,3s-.07,2.9-.07,4.9.02,3.63.07,4.89c.04,1.27.16,2.27.36,3,.19.73.51,1.25.96,1.56s1.04.51,1.79.58c.74.07,1.7.11,2.86.11Z"/>
        <path fill="#231f20" d="m725.67,203.4c-1.16,0-2.42-.04-3.78-.11-1.36-.07-2.69-.16-4-.25-1.31-.09-2.49-.21-3.53-.36v-5.36c1.1.09,2.22.18,3.35.27,1.13.09,2.2.15,3.22.18,1.01.03,1.88.04,2.59.04,1.49,0,2.63-.05,3.42-.16.79-.1,1.38-.29,1.76-.56.3-.21.5-.45.6-.71.1-.27.17-.59.2-.96.03-.37.04-.78.04-1.23,0-.66-.04-1.18-.11-1.59-.07-.4-.22-.72-.42-.96-.21-.24-.52-.42-.94-.54-.42-.12-.95-.21-1.61-.27l-6.66-.8c-1.28-.18-2.33-.5-3.15-.96-.82-.46-1.47-1.06-1.94-1.81-.48-.74-.8-1.64-.98-2.68s-.27-2.22-.27-3.53c0-2.03.29-3.64.87-4.85.58-1.21,1.39-2.12,2.41-2.73,1.03-.61,2.25-1.02,3.67-1.23,1.42-.21,2.94-.31,4.58-.31,1.19,0,2.42.04,3.69.11,1.27.07,2.46.18,3.58.31,1.12.13,2.06.28,2.84.42v5.27c-.75-.09-1.62-.18-2.62-.27-1-.09-2.03-.16-3.11-.2-1.07-.04-2.09-.07-3.04-.07-1.28,0-2.3.04-3.04.13-.75.09-1.34.25-1.79.49-.48.27-.77.62-.87,1.05-.1.43-.16.96-.16,1.59,0,.83.07,1.48.2,1.92.13.45.42.75.85.89.43.15,1.09.28,1.99.4l6.57.76c.81.09,1.56.24,2.26.45.7.21,1.34.54,1.92.98.58.45,1.07,1.07,1.45,1.88.21.42.37.9.49,1.45.12.55.22,1.18.29,1.88.07.7.11,1.48.11,2.35,0,1.76-.18,3.23-.54,4.4-.36,1.18-.86,2.11-1.5,2.79-.64.69-1.42,1.21-2.32,1.59-.91.37-1.91.61-3.02.72-1.1.1-2.29.16-3.58.16Z"/>
      </g>
    </g>
  </svg>
);

// ── Tiny icon components ───────────────────────────────────────────────────
const Icon = ({ name, size = 20, color = C.steelLight }) => {
  const icons = {
    dashboard: <><rect x="3" y="3" width="7" height="7" rx="1"/><rect x="14" y="3" width="7" height="7" rx="1"/><rect x="3" y="14" width="7" height="7" rx="1"/><rect x="14" y="14" width="7" height="7" rx="1"/></>,
    forms: <><path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"/><polyline points="14,2 14,8 20,8"/><line x1="16" y1="13" x2="8" y2="13"/><line x1="16" y1="17" x2="8" y2="17"/><polyline points="10,9 9,9 8,9"/></>,
    messages: <><path d="M21 15a2 2 0 0 1-2 2H7l-4 4V5a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2z"/></>,
    checklist: <><polyline points="9,11 12,14 22,4"/><path d="M21 12v7a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h11"/></>,
    fuel: <><line x1="3" y1="22" x2="3" y2="8"/><path d="M3 8l4-4h10l4 4v14H3z"/><line x1="3" y1="14" x2="21" y2="14"/><path d="M21 8v4"/></>,
    tools: <><path d="M14.7 6.3a1 1 0 0 0 0 1.4l1.6 1.6a1 1 0 0 0 1.4 0l3.77-3.77a6 6 0 0 1-7.94 7.94l-6.91 6.91a2.12 2.12 0 0 1-3-3l6.91-6.91a6 6 0 0 1 7.94-7.94l-3.76 3.76z"/></>,
    clock: <><circle cx="12" cy="12" r="10"/><polyline points="12,6 12,12 16,14"/></>,
    customer: <><path d="M20 21v-2a4 4 0 0 0-4-4H8a4 4 0 0 0-4 4v2"/><circle cx="12" cy="7" r="4"/></>,
    plus: <><line x1="12" y1="5" x2="12" y2="19"/><line x1="5" y1="12" x2="19" y2="12"/></>,
    send: <><line x1="22" y1="2" x2="11" y2="13"/><polygon points="22,2 15,22 11,13 2,9"/></>,
    chevronRight: <><polyline points="9,18 15,12 9,6"/></>,
    chevronLeft: <><polyline points="15,18 9,12 15,6"/></>,
    check: <><polyline points="20,6 9,17 4,12"/></>,
    x: <><line x1="18" y1="6" x2="6" y2="18"/><line x1="6" y1="6" x2="18" y2="18"/></>,
    bell: <><path d="M18 8A6 6 0 0 0 6 8c0 7-3 9-3 9h18s-3-2-3-9"/><path d="M13.73 21a2 2 0 0 1-3.46 0"/></>,
    star: <><polygon points="12,2 15.09,8.26 22,9.27 17,14.14 18.18,21.02 12,17.77 5.82,21.02 7,14.14 2,9.27 8.91,8.26"/></>,
    askpro: <><circle cx="12" cy="12" r="10"/><path d="M9.09 9a3 3 0 0 1 5.83 1c0 2-3 3-3 3"/><line x1="12" y1="17" x2="12.01" y2="17"/></>,
    perdiem: <><path d="M3 9l9-7 9 7v11a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2z"/><polyline points="9,22 9,12 15,12 15,22"/></>,
    yardsign: <><rect x="3" y="3" width="18" height="13" rx="2"/><line x1="12" y1="16" x2="12" y2="21"/><line x1="8" y1="21" x2="16" y2="21"/></>,
    receipt: <><path d="M4 2v20l2-1 2 1 2-1 2 1 2-1 2 1 2-1 2 1V2l-2 1-2-1-2 1-2-1-2 1-2-1-2 1-2-1z"/><line x1="8" y1="8" x2="16" y2="8"/><line x1="8" y1="12" x2="16" y2="12"/><line x1="8" y1="16" x2="12" y2="16"/></>,
    paysheet: <><path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"/><polyline points="14,2 14,8 20,8"/><line x1="16" y1="13" x2="8" y2="13"/><line x1="16" y1="17" x2="8" y2="17"/><line x1="10" y1="9" x2="8" y2="9"/></>,
  };
  return (
    <svg width={size} height={size} viewBox="0 0 24 24" fill="none" stroke={color} strokeWidth="2" strokeLinecap="round" strokeLinejoin="round">
      {icons[name]}
    </svg>
  );
};

// ── Shared input styles ────────────────────────────────────────────────────
const inputStyle = {
  width: "100%",
  background: "#111",
  border: `1px solid ${C.border}`,
  borderRadius: 8,
  color: C.white,
  padding: "10px 14px",
  fontSize: 14,
  outline: "none",
  boxSizing: "border-box",
  fontFamily: "inherit",
};

const labelStyle = {
  display: "block",
  fontSize: 12,
  fontWeight: 700,
  color: C.steelLight,
  textTransform: "uppercase",
  letterSpacing: "0.08em",
  marginBottom: 6,
};

const fieldGroup = { marginBottom: 16 };

// ── FORM: Job Site Checklist ───────────────────────────────────────────────
const JobSiteChecklist = ({ onSubmit }) => {
  const [data, setData] = useState({
    jobAddress: "", techName: "", date: new Date().toISOString().split("T")[0],
    safetyGear: false, siteClean: false, materialsOnSite: false,
    equipmentCheck: false, permitsPosted: false, hazards: false,
    notes: "", condition: "good",
  });
  const checks = [
    { key: "safetyGear", label: "Safety gear on site" },
    { key: "siteClean", label: "Site clean & organized" },
    { key: "materialsOnSite", label: "Materials delivered & staged" },
    { key: "equipmentCheck", label: "Equipment inspected" },
    { key: "permitsPosted", label: "Permits posted" },
    { key: "hazards", label: "Hazards identified & addressed" },
  ];
  return (
    <div>
      <div style={fieldGroup}>
        <label style={labelStyle}>Job Address</label>
        <input style={inputStyle} placeholder="123 Main St, City, MN" value={data.jobAddress} onChange={e => setData({...data, jobAddress: e.target.value})} />
      </div>
      <div style={{ display: "grid", gridTemplateColumns: "1fr 1fr", gap: 12, marginBottom: 16 }}>
        <div>
          <label style={labelStyle}>Technician</label>
          <input style={inputStyle} placeholder="Your name" value={data.techName} onChange={e => setData({...data, techName: e.target.value})} />
        </div>
        <div>
          <label style={labelStyle}>Date</label>
          <input type="date" style={inputStyle} value={data.date} onChange={e => setData({...data, date: e.target.value})} />
        </div>
      </div>
      <div style={{ marginBottom: 16 }}>
        <label style={labelStyle}>Site Condition</label>
        <div style={{ display: "flex", gap: 8 }}>
          {["good","fair","poor"].map(c => (
            <button key={c} onClick={() => setData({...data, condition: c})}
              style={{ flex:1, padding:"9px 0", borderRadius:8, border:`2px solid ${data.condition===c ? C.red : C.border}`,
                background: data.condition===c ? `${C.red}22` : "transparent", color: data.condition===c ? C.red : C.steelLight,
                fontWeight:700, fontSize:13, textTransform:"uppercase", letterSpacing:"0.06em", cursor:"pointer" }}>
              {c}
            </button>
          ))}
        </div>
      </div>
      <label style={labelStyle}>Checklist Items</label>
      <div style={{ background: "#111", borderRadius: 10, border: `1px solid ${C.border}`, marginBottom: 16, overflow: "hidden" }}>
        {checks.map((c, i) => (
          <div key={c.key} onClick={() => setData({...data, [c.key]: !data[c.key]})}
            style={{ display:"flex", alignItems:"center", justifyContent:"space-between", padding:"13px 16px",
              borderBottom: i < checks.length-1 ? `1px solid ${C.border}` : "none", cursor:"pointer" }}>
            <span style={{ fontSize:14, color: data[c.key] ? C.white : C.steelLight }}>{c.label}</span>
            <div style={{ width:24, height:24, borderRadius:6, border:`2px solid ${data[c.key] ? C.red : C.steelDim}`,
              background: data[c.key] ? C.red : "transparent", display:"flex", alignItems:"center", justifyContent:"center", flexShrink:0 }}>
              {data[c.key] && <Icon name="check" size={14} color="#fff" />}
            </div>
          </div>
        ))}
      </div>
      <div style={fieldGroup}>
        <label style={labelStyle}>Notes</label>
        <textarea style={{...inputStyle, minHeight:80, resize:"vertical"}} placeholder="Any additional observations..." value={data.notes} onChange={e => setData({...data, notes: e.target.value})} />
      </div>
      <button onClick={() => onSubmit({ form: "Job Site Checklist", ...data })} style={submitBtn}>Submit Checklist</button>
    </div>
  );
};

// ── FORM: Fuel Capture ─────────────────────────────────────────────────────
const FuelCapture = ({ onSubmit }) => {
  const [data, setData] = useState({ techName:"", vehicle:"", date: new Date().toISOString().split("T")[0], gallons:"", pricePerGal:"", odometer:"", station:"", notes:"" });
  const total = data.gallons && data.pricePerGal ? (parseFloat(data.gallons) * parseFloat(data.pricePerGal)).toFixed(2) : null;
  return (
    <div>
      <div style={{ display:"grid", gridTemplateColumns:"1fr 1fr", gap:12, marginBottom:16 }}>
        <div><label style={labelStyle}>Technician</label><input style={inputStyle} placeholder="Your name" value={data.techName} onChange={e => setData({...data, techName: e.target.value})} /></div>
        <div><label style={labelStyle}>Date</label><input type="date" style={inputStyle} value={data.date} onChange={e => setData({...data, date: e.target.value})} /></div>
      </div>
      <div style={fieldGroup}><label style={labelStyle}>Vehicle / Truck #</label><input style={inputStyle} placeholder="e.g. Truck 3 / F-250" value={data.vehicle} onChange={e => setData({...data, vehicle: e.target.value})} /></div>
      <div style={{ display:"grid", gridTemplateColumns:"1fr 1fr", gap:12, marginBottom:16 }}>
        <div><label style={labelStyle}>Gallons</label><input type="number" style={inputStyle} placeholder="0.0" value={data.gallons} onChange={e => setData({...data, gallons: e.target.value})} /></div>
        <div><label style={labelStyle}>Price / Gal ($)</label><input type="number" style={inputStyle} placeholder="0.00" value={data.pricePerGal} onChange={e => setData({...data, pricePerGal: e.target.value})} /></div>
      </div>
      {total && (
        <div style={{ background:`${C.red}18`, border:`1px solid ${C.red}44`, borderRadius:10, padding:"14px 16px", marginBottom:16, display:"flex", justifyContent:"space-between", alignItems:"center" }}>
          <span style={{ color:C.steelLight, fontSize:13, fontWeight:700, textTransform:"uppercase", letterSpacing:"0.06em" }}>Total Cost</span>
          <span style={{ color:C.red, fontSize:22, fontWeight:900 }}>${total}</span>
        </div>
      )}
      <div style={{ display:"grid", gridTemplateColumns:"1fr 1fr", gap:12, marginBottom:16 }}>
        <div><label style={labelStyle}>Odometer</label><input type="number" style={inputStyle} placeholder="Miles" value={data.odometer} onChange={e => setData({...data, odometer: e.target.value})} /></div>
        <div><label style={labelStyle}>Gas Station</label><input style={inputStyle} placeholder="Station name" value={data.station} onChange={e => setData({...data, station: e.target.value})} /></div>
      </div>
      <div style={fieldGroup}><label style={labelStyle}>Notes</label><textarea style={{...inputStyle, minHeight:70, resize:"vertical"}} placeholder="Anything unusual..." value={data.notes} onChange={e => setData({...data, notes: e.target.value})} /></div>
      <button onClick={() => onSubmit({ form: "Fuel Capture", ...data })} style={submitBtn}>Submit Fuel Log</button>
    </div>
  );
};

// ── FORM: Job Tool Tracking ────────────────────────────────────────────────
const ToolTracking = ({ onSubmit }) => {
  const [data, setData] = useState({ techName:"", jobAddress:"", date: new Date().toISOString().split("T")[0], tools:[], newTool:"", newQty:"1", notes:"" });
  const addTool = () => {
    if (!data.newTool.trim()) return;
    setData({...data, tools:[...data.tools, { name:data.newTool, qty:data.newQty, returned:false }], newTool:"", newQty:"1"});
  };
  const toggleReturn = (i) => {
    const tools = [...data.tools]; tools[i].returned = !tools[i].returned; setData({...data, tools});
  };
  const removeTool = (i) => { setData({...data, tools: data.tools.filter((_,idx)=>idx!==i)}); };
  return (
    <div>
      <div style={{ display:"grid", gridTemplateColumns:"1fr 1fr", gap:12, marginBottom:16 }}>
        <div><label style={labelStyle}>Technician</label><input style={inputStyle} placeholder="Your name" value={data.techName} onChange={e => setData({...data, techName: e.target.value})} /></div>
        <div><label style={labelStyle}>Date</label><input type="date" style={inputStyle} value={data.date} onChange={e => setData({...data, date: e.target.value})} /></div>
      </div>
      <div style={fieldGroup}><label style={labelStyle}>Job Address</label><input style={inputStyle} placeholder="Job site address" value={data.jobAddress} onChange={e => setData({...data, jobAddress: e.target.value})} /></div>
      <label style={labelStyle}>Add Tools / Equipment</label>
      <div style={{ display:"flex", gap:8, marginBottom:12 }}>
        <input style={{...inputStyle, flex:3}} placeholder="Tool or equipment name" value={data.newTool} onChange={e => setData({...data, newTool: e.target.value})} onKeyDown={e => e.key==="Enter" && addTool()} />
        <input type="number" style={{...inputStyle, flex:1, textAlign:"center"}} placeholder="Qty" value={data.newQty} onChange={e => setData({...data, newQty: e.target.value})} />
        <button onClick={addTool} style={{ background:C.red, border:"none", borderRadius:8, padding:"10px 14px", cursor:"pointer", flexShrink:0 }}><Icon name="plus" size={18} color="#fff" /></button>
      </div>
      {data.tools.length > 0 && (
        <div style={{ background:"#111", borderRadius:10, border:`1px solid ${C.border}`, marginBottom:16, overflow:"hidden" }}>
          {data.tools.map((t,i) => (
            <div key={i} style={{ display:"flex", alignItems:"center", gap:10, padding:"12px 14px", borderBottom: i<data.tools.length-1 ? `1px solid ${C.border}` : "none" }}>
              <div onClick={() => toggleReturn(i)} style={{ width:22, height:22, borderRadius:5, border:`2px solid ${t.returned ? C.success : C.steelDim}`, background: t.returned ? C.success : "transparent", display:"flex", alignItems:"center", justifyContent:"center", cursor:"pointer", flexShrink:0 }}>
                {t.returned && <Icon name="check" size={13} color="#fff" />}
              </div>
              <span style={{ flex:1, fontSize:14, color: t.returned ? C.steelLight : C.white, textDecoration: t.returned ? "line-through" : "none" }}>{t.name}</span>
              <span style={{ fontSize:12, color:C.steelLight, background:C.steelDim, borderRadius:4, padding:"2px 8px" }}>x{t.qty}</span>
              <button onClick={() => removeTool(i)} style={{ background:"none", border:"none", cursor:"pointer", padding:2 }}><Icon name="x" size={16} color={C.steelLight} /></button>
            </div>
          ))}
        </div>
      )}
      <div style={fieldGroup}><label style={labelStyle}>Notes</label><textarea style={{...inputStyle, minHeight:70, resize:"vertical"}} placeholder="Missing items, damage, etc." value={data.notes} onChange={e => setData({...data, notes: e.target.value})} /></div>
      <button onClick={() => onSubmit({ form: "Tool Tracking", ...data })} style={submitBtn}>Submit Tool Log</button>
    </div>
  );
};

// ── FORM: Time Tracking ────────────────────────────────────────────────────
const TimeTracking = ({ onSubmit }) => {
  const [data, setData] = useState({ techName:"", date: new Date().toISOString().split("T")[0], jobAddress:"", timeIn:"", timeOut:"", breakMins:"30", jobType:"roofing", notes:"" });
  const calcHours = () => {
    if (!data.timeIn || !data.timeOut) return null;
    const [ih,im] = data.timeIn.split(":").map(Number);
    const [oh,om] = data.timeOut.split(":").map(Number);
    const total = (oh*60+om) - (ih*60+im) - parseInt(data.breakMins||0);
    return total > 0 ? (total/60).toFixed(2) : null;
  };
  const hours = calcHours();
  return (
    <div>
      <div style={{ display:"grid", gridTemplateColumns:"1fr 1fr", gap:12, marginBottom:16 }}>
        <div><label style={labelStyle}>Technician</label><input style={inputStyle} placeholder="Your name" value={data.techName} onChange={e => setData({...data, techName: e.target.value})} /></div>
        <div><label style={labelStyle}>Date</label><input type="date" style={inputStyle} value={data.date} onChange={e => setData({...data, date: e.target.value})} /></div>
      </div>
      <div style={fieldGroup}><label style={labelStyle}>Job Address</label><input style={inputStyle} placeholder="Job site address" value={data.jobAddress} onChange={e => setData({...data, jobAddress: e.target.value})} /></div>
      <div style={{ marginBottom:16 }}>
        <label style={labelStyle}>Job Type</label>
        <div style={{ display:"flex", flexWrap:"wrap", gap:8 }}>
          {["roofing","gutters","garage doors","siding","other"].map(t => (
            <button key={t} onClick={() => setData({...data, jobType:t})}
              style={{ padding:"8px 14px", borderRadius:8, border:`2px solid ${data.jobType===t ? C.red : C.border}`,
                background: data.jobType===t ? `${C.red}22` : "transparent", color: data.jobType===t ? C.red : C.steelLight,
                fontWeight:700, fontSize:12, textTransform:"uppercase", letterSpacing:"0.06em", cursor:"pointer" }}>
              {t}
            </button>
          ))}
        </div>
      </div>
      <div style={{ display:"grid", gridTemplateColumns:"1fr 1fr 1fr", gap:12, marginBottom:16 }}>
        <div><label style={labelStyle}>Time In</label><input type="time" style={inputStyle} value={data.timeIn} onChange={e => setData({...data, timeIn: e.target.value})} /></div>
        <div><label style={labelStyle}>Time Out</label><input type="time" style={inputStyle} value={data.timeOut} onChange={e => setData({...data, timeOut: e.target.value})} /></div>
        <div><label style={labelStyle}>Break (min)</label><input type="number" style={inputStyle} value={data.breakMins} onChange={e => setData({...data, breakMins: e.target.value})} /></div>
      </div>
      {hours && (
        <div style={{ background:`${C.red}18`, border:`1px solid ${C.red}44`, borderRadius:10, padding:"14px 16px", marginBottom:16, display:"flex", justifyContent:"space-between", alignItems:"center" }}>
          <span style={{ color:C.steelLight, fontSize:13, fontWeight:700, textTransform:"uppercase", letterSpacing:"0.06em" }}>Total Hours</span>
          <span style={{ color:C.red, fontSize:22, fontWeight:900 }}>{hours} hrs</span>
        </div>
      )}
      <div style={fieldGroup}><label style={labelStyle}>Notes</label><textarea style={{...inputStyle, minHeight:70, resize:"vertical"}} placeholder="Work completed, issues..." value={data.notes} onChange={e => setData({...data, notes: e.target.value})} /></div>
      <button onClick={() => onSubmit({ form: "Time Tracking", ...data })} style={submitBtn}>Submit Time Log</button>
    </div>
  );
};

// ── FORM: Customer Review Request (SMS pre-fill) ───────────────────────────
const CustomerFollowUp = ({ onSubmit }) => {
  const REVIEW_LINK = "https://maps.app.goo.gl/bxnQbi5m3h6QKQzZ9?g_st=ic";
  const [data, setData] = useState({ techName:"", customerName:"", address:"", phone:"", jobType:"roofing", customMsg:"" });

  const autoMsg = `Hi ${data.customerName || "there"}! This is the team from Advantage Home Pros. We just completed your ${data.jobType} project and hope everything looks great! If you're happy with our work, we'd really appreciate a quick Google review — it only takes a minute and means the world to us 🙏 Here's the link: ${REVIEW_LINK}`;

  const openSMS = () => {
    if (!data.phone.trim()) return;
    const msg = data.customMsg.trim() || autoMsg;
    const clean = data.phone.replace(/\D/g, "");
    window.open(`sms:${clean}?body=${encodeURIComponent(msg)}`, "_self");
    onSubmit({ form:"Customer Follow-Up", ...data });
  };

  return (
    <div>
      {/* Info banner */}
      <div style={{ background:"#4285F418", border:"1px solid #4285F444", borderRadius:12, padding:"12px 14px", marginBottom:20, display:"flex", gap:10, alignItems:"flex-start" }}>
        <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="#4285F4" strokeWidth="2" strokeLinecap="round" strokeLinejoin="round" style={{ flexShrink:0, marginTop:1 }}>
          <circle cx="12" cy="12" r="10"/><line x1="12" y1="8" x2="12" y2="12"/><line x1="12" y1="16" x2="12.01" y2="16"/>
        </svg>
        <div style={{ fontSize:12, color:C.steelLight, lineHeight:1.6 }}>
          Fill in the customer info below. Tap <strong style={{ color:C.white }}>Send Review Request</strong> and your phone's texting app will open with everything pre-filled — just hit send.
        </div>
      </div>

      <div style={fieldGroup}>
        <label style={labelStyle}>Your Name</label>
        <input style={inputStyle} placeholder="Your name" value={data.techName} onChange={e => setData({...data, techName: e.target.value})} />
      </div>
      <div style={fieldGroup}>
        <label style={labelStyle}>Customer Name</label>
        <input style={inputStyle} placeholder="e.g. Sarah Johnson" value={data.customerName} onChange={e => setData({...data, customerName: e.target.value})} />
      </div>
      <div style={fieldGroup}>
        <label style={labelStyle}>Customer Address</label>
        <input style={inputStyle} placeholder="123 Main St, City, MN" value={data.address} onChange={e => setData({...data, address: e.target.value})} />
      </div>
      <div style={fieldGroup}>
        <label style={labelStyle}>Customer Phone Number</label>
        <input type="tel" style={inputStyle} placeholder="(612) 000-0000" value={data.phone} onChange={e => setData({...data, phone: e.target.value})} />
      </div>

      <div style={{ marginBottom:16 }}>
        <label style={labelStyle}>Job Type</label>
        <div style={{ display:"flex", flexWrap:"wrap", gap:8 }}>
          {["roofing","gutters","garage door","siding","other"].map(t => (
            <button key={t} onClick={() => setData({...data, jobType:t})}
              style={{ padding:"8px 14px", borderRadius:8, border:`2px solid ${data.jobType===t ? C.red : C.border}`,
                background: data.jobType===t ? `${C.red}22` : "transparent",
                color: data.jobType===t ? C.red : C.steelLight,
                fontWeight:700, fontSize:12, textTransform:"capitalize", cursor:"pointer" }}>
              {t}
            </button>
          ))}
        </div>
      </div>

      {/* Live message preview */}
      <div style={{ marginBottom:16 }}>
        <label style={labelStyle}>Message Preview</label>
        <div style={{ background:"#111", border:`1px solid ${C.border}`, borderRadius:10, padding:14 }}>
          <div style={{ fontSize:13, color:C.steelLight, lineHeight:1.7 }}>{data.customMsg.trim() || autoMsg}</div>
        </div>
        <div style={{ fontSize:11, color:C.steelLight, marginTop:5 }}>Updates live as you fill in the form above.</div>
      </div>

      <div style={fieldGroup}>
        <label style={labelStyle}>Custom Message <span style={{ color:C.steelDim, fontWeight:400, textTransform:"none", letterSpacing:0 }}>(optional — replaces preview)</span></label>
        <textarea style={{...inputStyle, minHeight:80, resize:"vertical"}}
          placeholder="Leave blank to use the auto-generated message above..."
          value={data.customMsg} onChange={e => setData({...data, customMsg: e.target.value})} />
      </div>

      <button onClick={openSMS} disabled={!data.phone.trim()}
        style={{ width:"100%", padding:"15px 0", background: data.phone.trim() ? "#4285F4" : C.steelDim,
          border:"none", borderRadius:10, color:"#fff", fontSize:15, fontWeight:800,
          letterSpacing:"0.04em", cursor: data.phone.trim() ? "pointer" : "default",
          display:"flex", alignItems:"center", justifyContent:"center", gap:10, marginTop:8 }}>
        <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="white" strokeWidth="2" strokeLinecap="round" strokeLinejoin="round">
          <path d="M21 15a2 2 0 0 1-2 2H7l-4 4V5a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2z"/>
        </svg>
        Send Review Request
      </button>
    </div>
  );
};

// ── FORM: Per Diem ────────────────────────────────────────────────────────
const PerDiem = ({ onSubmit, sheetsUrl }) => {
  const [data, setData] = useState({ name:"", location:"", nights:"", dates:"", homeLocation:"" });
  const [submitting, setSubmitting] = useState(false);

  const handleSubmit = async () => {
    if (!data.name || !data.location || !data.nights || !data.dates || !data.homeLocation) return;
    setSubmitting(true);
    // Post to Google Sheets via Apps Script if URL is configured
    if (sheetsUrl) {
      try {
        await fetch(sheetsUrl, {
          method:"POST", mode:"no-cors",
          headers:{ "Content-Type":"application/json" },
          body: JSON.stringify({ ...data, timestamp: new Date().toISOString(), form:"Per Diem" })
        });
      } catch (e) { console.warn("Sheets sync failed:", e); }
    }
    setSubmitting(false);
    onSubmit({ form:"Per Diem", ...data });
  };

  const ready = data.name && data.location && data.nights && data.dates && data.homeLocation;

  return (
    <div>
      {/* Policy banner */}
      <div style={{ background:`${C.warning}18`, border:`1px solid ${C.warning}44`, borderRadius:12, padding:"12px 14px", marginBottom:20 }}>
        <div style={{ fontSize:12, color:C.warning, fontWeight:800, marginBottom:4, textTransform:"uppercase", letterSpacing:"0.06em" }}>⚠ Per Diem Policy</div>
        <div style={{ fontSize:12, color:C.steelLight, lineHeight:1.6 }}>
          Fill out to get your per diem paid. All dates need to be filled out and are subject to approval. <strong style={{ color:C.white }}>YOU ARE RESPONSIBLE TO GET THESE TURNED IN ON TIME TO BE PAID.</strong>
        </div>
        <div style={{ fontSize:12, color:C.white, fontWeight:700, marginTop:8, lineHeight:1.5, borderTop:`1px solid ${C.warning}33`, paddingTop:8 }}>
          You are only eligible for per diem if you spend the night away from your home location.
        </div>
      </div>

      <div style={fieldGroup}>
        <label style={labelStyle}>Name <span style={{ color:C.red }}>*</span></label>
        <input style={inputStyle} placeholder="Your full name" value={data.name} onChange={e => setData({...data, name: e.target.value})} />
      </div>
      <div style={fieldGroup}>
        <label style={labelStyle}>Location / Destination <span style={{ color:C.red }}>*</span></label>
        <input style={inputStyle} placeholder="City, State" value={data.location} onChange={e => setData({...data, location: e.target.value})} />
      </div>
      <div style={fieldGroup}>
        <label style={labelStyle}>Number of Nights <span style={{ color:C.red }}>*</span></label>
        <input type="number" style={inputStyle} placeholder="e.g. 3" min="1" value={data.nights} onChange={e => setData({...data, nights: e.target.value})} />
      </div>
      <div style={fieldGroup}>
        <label style={labelStyle}>Dates <span style={{ color:C.red }}>*</span></label>
        <input style={inputStyle} placeholder="e.g. Apr 14 – Apr 17" value={data.dates} onChange={e => setData({...data, dates: e.target.value})} />
      </div>
      <div style={fieldGroup}>
        <label style={labelStyle}>Home Location <span style={{ color:C.red }}>*</span></label>
        <input style={inputStyle} placeholder="Your home city/base" value={data.homeLocation} onChange={e => setData({...data, homeLocation: e.target.value})} />
      </div>

      {sheetsUrl ? (
        <div style={{ display:"flex", alignItems:"center", gap:6, marginBottom:12, fontSize:11, color:C.success }}>
          <svg width="12" height="12" viewBox="0 0 24 24" fill="none" stroke={C.success} strokeWidth="2.5"><polyline points="20,6 9,17 4,12"/></svg>
          Connected to Google Sheets — submission will sync automatically
        </div>
      ) : (
        <div style={{ display:"flex", alignItems:"center", gap:6, marginBottom:12, fontSize:11, color:C.steelLight }}>
          <svg width="12" height="12" viewBox="0 0 24 24" fill="none" stroke={C.steelLight} strokeWidth="2"><circle cx="12" cy="12" r="10"/><line x1="12" y1="8" x2="12" y2="12"/><line x1="12" y1="16" x2="12.01" y2="16"/></svg>
          Google Sheets not connected yet — submissions saved locally
        </div>
      )}

      <button onClick={handleSubmit} disabled={!ready || submitting}
        style={{ ...submitBtn, background: ready && !submitting ? C.red : C.steelDim, cursor: ready && !submitting ? "pointer" : "default",
          display:"flex", alignItems:"center", justifyContent:"center", gap:8 }}>
        {submitting ? "Submitting..." : "Submit Per Diem"}
      </button>
    </div>
  );
};


// ── FORM: Yard Sign ────────────────────────────────────────────────────────
const YardSign = ({ onSubmit }) => {
  const [data, setData] = useState({ techName:"", address:"", notes:"" });
  const [photo, setPhoto] = useState(null);

  const handlePhoto = async (e) => {
    const file = e.target.files?.[0];
    if (!file) return;
    const reader = new FileReader();
    reader.onload = ev => setPhoto(ev.target.result);
    reader.readAsDataURL(file);
  };

  const ready = data.techName && data.address && photo;

  return (
    <div>
      <div style={{ background:`${C.red}18`, border:`1px solid ${C.red}33`, borderRadius:12, padding:"12px 14px", marginBottom:20, display:"flex", gap:10, alignItems:"center" }}>
        <span style={{ fontSize:22 }}>🪧</span>
        <div style={{ fontSize:12, color:C.steelLight, lineHeight:1.6 }}>
          Place the sign, snap a photo, enter the address. Your submission counts toward the <strong style={{ color:C.white }}>Yard Sign Leaderboard</strong>.
        </div>
      </div>

      <div style={fieldGroup}>
        <label style={labelStyle}>Your Name <span style={{ color:C.red }}>*</span></label>
        <input style={inputStyle} placeholder="Your name" value={data.techName} onChange={e => setData({...data, techName: e.target.value})} />
      </div>
      <div style={fieldGroup}>
        <label style={labelStyle}>Sign Location / Address <span style={{ color:C.red }}>*</span></label>
        <input style={inputStyle} placeholder="123 Main St, City, MN" value={data.address} onChange={e => setData({...data, address: e.target.value})} />
      </div>

      {/* Photo */}
      <div style={{ marginBottom:16 }}>
        <label style={labelStyle}>Photo of Sign <span style={{ color:C.red }}>*</span></label>
        {photo ? (
          <div style={{ position:"relative" }}>
            <img src={photo} alt="Sign" style={{ width:"100%", maxHeight:200, objectFit:"cover", borderRadius:10, border:`2px solid ${C.red}44`, display:"block" }} />
            <button onClick={() => setPhoto(null)}
              style={{ position:"absolute", top:8, right:8, background:"rgba(0,0,0,0.75)", border:"none",
                borderRadius:"50%", width:28, height:28, display:"flex", alignItems:"center", justifyContent:"center", cursor:"pointer" }}>
              <Icon name="x" size={14} color="#fff" />
            </button>
          </div>
        ) : (
          <label style={{ display:"flex", alignItems:"center", gap:12, background:"#111", border:`2px dashed ${C.border}`,
            borderRadius:10, padding:"14px 16px", cursor:"pointer" }}>
            <input type="file" accept="image/*" multiple={false} onChange={handlePhoto} style={{ display:"none" }} />
            <div style={{ width:40, height:40, borderRadius:10, background:C.steelDim, display:"flex", alignItems:"center", justifyContent:"center", flexShrink:0 }}>
              <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke={C.steelLight} strokeWidth="2" strokeLinecap="round" strokeLinejoin="round">
                <rect x="3" y="3" width="18" height="18" rx="2"/><circle cx="8.5" cy="8.5" r="1.5"/><polyline points="21,15 16,10 5,21"/>
              </svg>
            </div>
            <div>
              <div style={{ fontSize:14, fontWeight:700, color:C.white }}>Take or Upload Photo</div>
              <div style={{ fontSize:11, color:C.steelLight, marginTop:2 }}>Camera or photo library</div>
            </div>
          </label>
        )}
      </div>

      <div style={fieldGroup}>
        <label style={labelStyle}>Notes <span style={{ color:C.steelDim, fontWeight:400, textTransform:"none", letterSpacing:0 }}>(optional)</span></label>
        <textarea style={{...inputStyle, minHeight:60, resize:"vertical"}} placeholder="Any notes about the location..." value={data.notes} onChange={e => setData({...data, notes: e.target.value})} />
      </div>

      <button onClick={() => ready && onSubmit({ form:"Yard Sign", ...data, photo })} disabled={!ready}
        style={{ ...submitBtn, background: ready ? C.red : C.steelDim, cursor: ready ? "pointer" : "default",
          display:"flex", alignItems:"center", justifyContent:"center", gap:8 }}>
        🪧 Submit Yard Sign
      </button>
    </div>
  );
};


// ── FORM: Receipt Capture ─────────────────────────────────────────────────
const ReceiptCapture = ({ onSubmit }) => {
  const [data, setData] = useState({
    name:"", date: new Date().toISOString().split("T")[0],
    merchantName:"", expenseCategory:"", dollarAmount:"",
    businessUnit:"", jobName:"", notes:""
  });
  const [receipt, setReceipt] = useState(null);

  const expenseCategories = [
    "Materials", "Tools & Equipment", "Fuel", "Lodging", "Meals",
    "Subcontractor", "Vehicle", "Office Supplies", "Other"
  ];
  const businessUnits = [
    "Brainerd", "Alexandria", "Des Moines", "Minneapolis",
    "Rhinelander", "Princeton", "Roofing", "BBQ"
  ];

  const handleReceiptPhoto = (e) => {
    const file = e.target.files?.[0];
    if (!file) return;
    const reader = new FileReader();
    reader.onload = ev => setReceipt(ev.target.result);
    reader.readAsDataURL(file);
  };

  const ready = data.name && data.date && data.merchantName &&
    data.expenseCategory && data.dollarAmount && data.businessUnit && receipt;

  return (
    <div>
      {/* Banner */}
      <div style={{ background:`${C.red}18`, border:`1px solid ${C.red}33`, borderRadius:12,
        padding:"10px 14px", marginBottom:20, fontSize:12, color:C.steelLight, lineHeight:1.6 }}>
        🧾 <strong style={{ color:C.white }}>Please use for all receipts.</strong> Photo of receipt is required.
      </div>

      <div style={fieldGroup}>
        <label style={labelStyle}>Name <span style={{ color:C.red }}>*</span></label>
        <input style={inputStyle} placeholder="Your full name" value={data.name} onChange={e => setData({...data, name: e.target.value})} />
      </div>

      <div style={fieldGroup}>
        <label style={labelStyle}>Date <span style={{ color:C.red }}>*</span></label>
        <input type="date" style={inputStyle} value={data.date} onChange={e => setData({...data, date: e.target.value})} />
      </div>

      <div style={fieldGroup}>
        <label style={labelStyle}>Merchant Name <span style={{ color:C.red }}>*</span></label>
        <input style={inputStyle} placeholder="e.g. Home Depot, Kwik Trip" value={data.merchantName} onChange={e => setData({...data, merchantName: e.target.value})} />
      </div>

      <div style={fieldGroup}>
        <label style={labelStyle}>Expense Category <span style={{ color:C.red }}>*</span></label>
        <select style={{...inputStyle, appearance:"none"}} value={data.expenseCategory} onChange={e => setData({...data, expenseCategory: e.target.value})}>
          <option value="">Choose...</option>
          {expenseCategories.map(c => <option key={c} value={c}>{c}</option>)}
        </select>
      </div>

      <div style={fieldGroup}>
        <label style={labelStyle}>Dollar Amount <span style={{ color:C.red }}>*</span></label>
        <div style={{ position:"relative" }}>
          <span style={{ position:"absolute", left:14, top:"50%", transform:"translateY(-50%)",
            color:C.steelLight, fontWeight:700, fontSize:15 }}>$</span>
          <input type="number" step="0.01" min="0"
            style={{...inputStyle, paddingLeft:28}} placeholder="0.00"
            value={data.dollarAmount} onChange={e => setData({...data, dollarAmount: e.target.value})} />
        </div>
      </div>

      <div style={{ marginBottom:16 }}>
        <label style={labelStyle}>Business Unit <span style={{ color:C.red }}>*</span></label>
        <div style={{ display:"grid", gridTemplateColumns:"1fr 1fr", gap:8 }}>
          {businessUnits.map(u => (
            <button key={u} onClick={() => setData({...data, businessUnit:u})}
              style={{ padding:"10px 12px", borderRadius:10, textAlign:"left",
                border:`2px solid ${data.businessUnit===u ? C.red : C.border}`,
                background: data.businessUnit===u ? `${C.red}18` : "#111",
                color: data.businessUnit===u ? C.white : C.steelLight,
                fontWeight: data.businessUnit===u ? 800 : 600,
                fontSize:13, cursor:"pointer", display:"flex", alignItems:"center", gap:8 }}>
              <div style={{ width:14, height:14, borderRadius:"50%", flexShrink:0,
                border:`2px solid ${data.businessUnit===u ? C.red : C.steelDim}`,
                background: data.businessUnit===u ? C.red : "transparent" }} />
              {u}
            </button>
          ))}
        </div>
      </div>

      <div style={fieldGroup}>
        <label style={labelStyle}>Job Name</label>
        <input style={inputStyle} placeholder="e.g. Smith Reroof" value={data.jobName} onChange={e => setData({...data, jobName: e.target.value})} />
      </div>

      <div style={fieldGroup}>
        <label style={labelStyle}>Notes</label>
        <textarea style={{...inputStyle, minHeight:70, resize:"vertical"}}
          placeholder="Any additional details..."
          value={data.notes} onChange={e => setData({...data, notes: e.target.value})} />
      </div>

      {/* Receipt photo */}
      <div style={{ marginBottom:16 }}>
        <label style={labelStyle}>Picture of Receipt <span style={{ color:C.red }}>*</span></label>
        {receipt ? (
          <div style={{ position:"relative" }}>
            <img src={receipt} alt="Receipt"
              style={{ width:"100%", maxHeight:220, objectFit:"cover", borderRadius:10,
                border:`2px solid ${C.red}44`, display:"block" }} />
            <button onClick={() => setReceipt(null)}
              style={{ position:"absolute", top:8, right:8, background:"rgba(0,0,0,0.75)",
                border:"none", borderRadius:"50%", width:28, height:28,
                display:"flex", alignItems:"center", justifyContent:"center", cursor:"pointer" }}>
              <Icon name="x" size={14} color="#fff" />
            </button>
            <div style={{ position:"absolute", bottom:8, left:8, background:"rgba(0,0,0,0.7)",
              borderRadius:6, padding:"3px 8px", fontSize:10, color:"#fff", fontWeight:700 }}>
              ✓ Receipt attached
            </div>
          </div>
        ) : (
          <label style={{ display:"flex", alignItems:"center", gap:12, background:"#111",
            border:`2px dashed ${C.border}`, borderRadius:10, padding:"14px 16px", cursor:"pointer" }}>
            <input type="file" accept="image/*" onChange={handleReceiptPhoto} style={{ display:"none" }} />
            <div style={{ width:40, height:40, borderRadius:10, background:C.steelDim,
              display:"flex", alignItems:"center", justifyContent:"center", flexShrink:0 }}>
              <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke={C.steelLight} strokeWidth="2" strokeLinecap="round" strokeLinejoin="round">
                <rect x="3" y="3" width="18" height="18" rx="2"/>
                <circle cx="8.5" cy="8.5" r="1.5"/>
                <polyline points="21,15 16,10 5,21"/>
              </svg>
            </div>
            <div>
              <div style={{ fontSize:14, fontWeight:700, color:C.white }}>Take or Upload Photo</div>
              <div style={{ fontSize:11, color:C.steelLight, marginTop:2 }}>Camera or photo library · Max 10MB</div>
            </div>
          </label>
        )}
      </div>

      <button onClick={() => ready && onSubmit({ form:"Receipt Capture", ...data, receipt })}
        disabled={!ready}
        style={{ ...submitBtn, background: ready ? C.red : C.steelDim, cursor: ready ? "pointer" : "default",
          display:"flex", alignItems:"center", justifyContent:"center", gap:8 }}>
        🧾 Submit Receipt
      </button>
    </div>
  );
};


// ── FORM: Roof Close Out (Roofing & Siding) ───────────────────────────────
const PaySheet = ({ onSubmit, sheetsUrl }) => {
  // Focus-forward on Enter — attach ref to each input, call nxt(i) props on each field
  const inputRefs = useRef([]);
  const reg = (i) => (el) => { inputRefs.current[i] = el; };
  const fwd = (i) => (e) => {
    if (e.key === "Enter") {
      e.preventDefault();
      const all = inputRefs.current.filter(Boolean);
      const idx = all.indexOf(e.target);
      for (let j = idx + 1; j < all.length; j++) {
        if (!all[j].disabled && all[j].offsetParent !== null) {
          all[j].focus();
          break;
        }
      }
    }
  };
  const nxt = (i) => ({ ref: reg(i), onKeyDown: fwd(i) });
  const PROJECT_TYPES = [
    { id:"timberline3", label:"Roofing — 3 Bundle", sub:"3 Timberline UHDZ" },
    { id:"timberline4", label:"Roofing — 4 Bundle", sub:"4 GAF Timberline Ultra HD" },
    { id:"brava",       label:"Roofing — Brava Shakes", sub:"Brava Shake System" },
    { id:"siding",      label:"Siding", sub:"Vinyl / LP / Hardie / Steel / Shake" },
  ];

  const [projectType, setProjectType] = useState("");
  const [step, setStep] = useState(1); // 1=type select, 2=job info, 3=work, 4=additional, 5=review
  const [submitting, setSubmitting] = useState(false);

  // ── Shared job info ──
  const [job, setJob] = useState({ customer:"", address:"", supervisor:"", crew:"", subcontractor:"" });

  // ── Roofing work ──
  const [roofWork, setRoofWork] = useState({ pitch:"", totalSquares:"", layers:"", height:"" });
  const [newCon, setNewCon] = useState({ shingles:"", ridge:"", starter:"", osb:"", solids:"" });
  const [tearOff, setTearOff] = useState({ shingles:"", ridge:"", starter:"", osb:"", solids:"" });
  const [delivered, setDelivered] = useState({ shingles:"", ridge:"", starter:"", osb:"", solids:"" });
  const [leftover, setLeftover] = useState({ shingles:"", ridge:"", starter:"", osb:"", solids:"" });

  // ── Labour items (roofing) ──
  const [labour, setLabour] = useState({
    dropCarry:"", bringFromRoad:"", carryUp:"", heightCharge:"",
    replaceSkyLights:"", reflashSkyLights:"",
    kickoutFlashing:"", cutWall:"", freezeBoard:"",
    closeBoxVents:"", installBoxVents:"", ridgeVent:"",
    chimneyDaddle:"", flashChimney:"", removeChimney:"",
    osb:"", replace1x:"", batScreen:"", fasciaRepair:"",
    removeGutters:"", removeGutterGuards:"",
  });

  // ── Siding work ──
  const sidingTearOffTypes = ["Vinyl","Shake","Steel","LP","Hardie","Board & Batton"];
  const [sidingWork, setSidingWork] = useState({
    newConSquares1:"", newConSquares2:"",
    tearOffVinyl:"", tearOffShake:"", tearOffSteel:"", tearOffLP:"", tearOffHardie:"", tearOffBoardBatton:"",
    dropCarry:"", bringFromRoad:"", twoStoryPlus:"",
  });
  const [sidingDelivered, setSidingDelivered] = useState({ siding:"", osc:"", isc:"", dripCap:"" });
  const [sidingLeftover, setSidingLeftover] = useState({ siding:"", osc:"", isc:"", dripCap:"" });
  const [sidingAdditional, setSidingAdditional] = useState({ siding:"", osc:"", isc:"", dripCap:"" });
  const [sidingLabour, setSidingLabour] = useState({
    removeFasciaAlum:"", removeWoodenFascia:"", installFasciaAlum:"", installFasciaLP:"",
    installFasciaCustom:"", installFasciaWood:"",
    removeSoffitWood:"", removeSoffitAlum:"", installSoffitAlum:"",
    lightFixtures:"", flashing:"",
    doorWrapSingle:"", doorWrapDouble:"", doorWrapTriple:"",
    trim12:"", trim34:"", trimAbove4:"",
    replacePlywood:"", shutters:"", cornerBoxes:"",
  });
  const [sidingItems, setSidingItems] = useState({
    osc:"", siding:"", jChannel:"", battenStrips:"", tyvek:"",
    fChannel:"", soffit:"", fascia:"", birdBoxes:"", garageDoor:"",
  });
  const [notes, setNotes] = useState("");

  const isRoofing = ["timberline3","timberline4","brava"].includes(projectType);
  const isBrava = projectType === "brava";

  const sectionHeader = (title, emoji="") => (
    <div style={{ fontSize:12, fontWeight:800, color:C.red, textTransform:"uppercase",
      letterSpacing:"0.08em", marginBottom:10, marginTop:4, display:"flex", alignItems:"center", gap:6 }}>
      {emoji && <span>{emoji}</span>}{title}
    </div>
  );

  const numInput = (val, onChange, nxtProps={}) => (
    <input type="number" min="0" style={{...inputStyle, textAlign:"center", padding:"9px 10px"}}
      placeholder="0" value={val} onChange={e => onChange(e.target.value)} {...nxtProps} />
  );

  const row2 = (label, unit, val, onChange, nxtProps={}) => (
    <div style={{ display:"grid", gridTemplateColumns:"1fr 80px", gap:8, alignItems:"center", marginBottom:8 }}>
      <div style={{ fontSize:13, color:C.steelLight }}>{label}</div>
      <div style={{ display:"flex", alignItems:"center", gap:4 }}>
        {numInput(val, onChange, nxtProps)}
        {unit && <span style={{ fontSize:10, color:C.steelDim, whiteSpace:"nowrap" }}>{unit}</span>}
      </div>
    </div>
  );

  const handleSubmit = async () => {
    setSubmitting(true);
    const payload = { form:"Roof Close Out", projectType, job, roofWork, newCon, tearOff, delivered, leftover, labour, sidingWork, sidingDelivered, sidingLeftover, sidingAdditional, sidingLabour, sidingItems, notes, timestamp: new Date().toISOString() };
    if (sheetsUrl) {
      try {
        await fetch(sheetsUrl, { method:"POST", mode:"no-cors", headers:{"Content-Type":"application/json"}, body: JSON.stringify(payload) });
      } catch(e) { console.warn("Sheets sync failed", e); }
    }
    setSubmitting(false);
    onSubmit(payload);
  };

  // ── STEP 1: Project type selection ────────────────────────────────────────
  if (step === 1) return (
    <div>
      <div style={{ background:`${C.red}18`, border:`1px solid ${C.red}33`, borderRadius:12,
        padding:"10px 14px", marginBottom:20, fontSize:12, color:C.steelLight, lineHeight:1.6 }}>
        📋 <strong style={{ color:C.white }}>Roof Close Out.</strong> Select project type to load the correct form.
      </div>
      <label style={labelStyle}>Project Type <span style={{ color:C.red }}>*</span></label>
      <div style={{ display:"flex", flexDirection:"column", gap:10, marginBottom:20 }}>
        {PROJECT_TYPES.map(pt => (
          <button key={pt.id} onClick={() => setProjectType(pt.id)}
            style={{ background: projectType===pt.id ? `${C.red}18` : C.card,
              border:`2px solid ${projectType===pt.id ? C.red : C.border}`,
              borderRadius:12, padding:"14px 16px", cursor:"pointer", textAlign:"left",
              display:"flex", alignItems:"center", gap:12 }}>
            <div style={{ width:20, height:20, borderRadius:"50%", flexShrink:0,
              border:`2px solid ${projectType===pt.id ? C.red : C.steelDim}`,
              background: projectType===pt.id ? C.red : "transparent",
              display:"flex", alignItems:"center", justifyContent:"center" }}>
              {projectType===pt.id && <div style={{ width:8, height:8, borderRadius:"50%", background:"#fff" }} />}
            </div>
            <div>
              <div style={{ fontSize:14, fontWeight:800, color:C.white }}>{pt.label}</div>
              <div style={{ fontSize:11, color:C.steelLight, marginTop:2 }}>{pt.sub}</div>
            </div>
          </button>
        ))}
      </div>
      <button onClick={() => projectType && setStep(2)} disabled={!projectType}
        style={{ ...submitBtn, background: projectType ? C.red : C.steelDim, cursor: projectType ? "pointer" : "default" }}>
        Next: Job Info →
      </button>
    </div>
  );

  // ── STEP 2: Job info ──────────────────────────────────────────────────────
  if (step === 2) return (
    <div>
      <div style={{ display:"flex", alignItems:"center", gap:8, marginBottom:16, padding:"8px 12px",
        background:C.card, border:`1px solid ${C.border}`, borderRadius:10 }}>
        <span style={{ fontSize:11, color:C.steelLight }}>Project:</span>
        <span style={{ fontSize:12, fontWeight:800, color:C.red }}>{PROJECT_TYPES.find(p=>p.id===projectType)?.label}</span>
        <button onClick={() => setStep(1)} style={{ marginLeft:"auto", background:"none", border:"none",
          cursor:"pointer", fontSize:11, color:C.steelLight }}>Change</button>
      </div>
      {sectionHeader("Job Information","📍")}
      <div style={fieldGroup}><label style={labelStyle}>Customer Name <span style={{color:C.red}}>*</span></label>
        <input style={inputStyle} placeholder="Customer full name" value={job.customer} onChange={e=>setJob({...job,customer:e.target.value})} {...nxt(0)} /></div>
      <div style={fieldGroup}><label style={labelStyle}>Job Address <span style={{color:C.red}}>*</span></label>
        <input style={inputStyle} placeholder="123 Main St, City, MN" value={job.address} onChange={e=>setJob({...job,address:e.target.value})} {...nxt(1)} /></div>
      <div style={fieldGroup}><label style={labelStyle}>Job Supervisor <span style={{color:C.red}}>*</span></label>
        <input style={inputStyle} placeholder="Supervisor name" value={job.supervisor} onChange={e=>setJob({...job,supervisor:e.target.value})} {...nxt(2)} /></div>
      <div style={fieldGroup}><label style={labelStyle}>Crew</label>
        <input style={inputStyle} placeholder="Crew member names" value={job.crew} onChange={e=>setJob({...job,crew:e.target.value})} {...nxt(3)} /></div>
      {!isRoofing && <div style={fieldGroup}><label style={labelStyle}>Subcontractor</label>
        <input style={inputStyle} placeholder="Subcontractor name" value={job.subcontractor} onChange={e=>setJob({...job,subcontractor:e.target.value})} {...nxt(4)} /></div>}
      <div style={{ display:"grid", gridTemplateColumns:"1fr 1fr", gap:10, marginTop:8 }}>
        <button onClick={() => setStep(1)} style={{ ...submitBtn, background:C.steelDim }}>← Back</button>
        <button onClick={() => job.customer && job.address && job.supervisor && setStep(3)}
          disabled={!job.customer || !job.address || !job.supervisor}
          style={{ ...submitBtn, background: job.customer && job.address && job.supervisor ? C.red : C.steelDim,
            cursor: job.customer && job.address && job.supervisor ? "pointer" : "default", marginTop:0 }}>
          Next: Work →
        </button>
      </div>
    </div>
  );

  // ── STEP 3: Work details ──────────────────────────────────────────────────
  if (step === 3) return (
    <div>
      <div style={{ display:"flex", gap:8, marginBottom:16, flexWrap:"wrap" }}>
        {["Type","Job","Work","Add'l","Review"].map((s,i) => (
          <div key={s} style={{ fontSize:10, fontWeight:800, color: i+1===3 ? C.red : i+1<3 ? C.success : C.steelDim,
            textTransform:"uppercase", letterSpacing:"0.06em", display:"flex", alignItems:"center", gap:4 }}>
            {i+1<3 && <span>✓</span>}{s}{i<4 && <span style={{color:C.steelDim}}>›</span>}
          </div>
        ))}
      </div>

      {isRoofing ? (
        <>
          {sectionHeader("Roofing Work","🔨")}
          <div style={{ display:"grid", gridTemplateColumns:"1fr 1fr", gap:8, marginBottom:12 }}>
            <div><label style={labelStyle}>Pitch</label>
              <input style={inputStyle} placeholder="e.g. 6/12" value={roofWork.pitch} onChange={e=>setRoofWork({...roofWork,pitch:e.target.value})} {...nxt(5)} /></div>
            <div><label style={labelStyle}>Total Squares</label>
              <input type="number" style={inputStyle} placeholder="0" value={roofWork.totalSquares} onChange={e=>setRoofWork({...roofWork,totalSquares:e.target.value})} {...nxt(6)} /></div>
            <div><label style={labelStyle}>Layers</label>
              <input type="number" style={inputStyle} placeholder="0" value={roofWork.layers} onChange={e=>setRoofWork({...roofWork,layers:e.target.value})} {...nxt(7)} /></div>
            <div><label style={labelStyle}>Height</label>
              <input style={inputStyle} placeholder="e.g. 1 story" value={roofWork.height} onChange={e=>setRoofWork({...roofWork,height:e.target.value})} {...nxt(8)} /></div>
          </div>

          {sectionHeader("New Construction","🏗️")}
          {row2("Shingles","Bundles", newCon.shingles, v=>setNewCon({...newCon,shingles:v}), nxt(9))}
          {row2("Ridge","Bundles", newCon.ridge, v=>setNewCon({...newCon,ridge:v}), nxt(10))}
          {row2("Starter","Bundles", newCon.starter, v=>setNewCon({...newCon,starter:v}), nxt(11))}
          {isBrava && row2("Solids","Bundles", newCon.solids, v=>setNewCon({...newCon,solids:v}), nxt(12))}
          {row2("OSB","Pieces", newCon.osb, v=>setNewCon({...newCon,osb:v}), nxt(13))}

          {sectionHeader("Tear Off / Shingle","🪚")}
          {row2("Shingles","Bundles", tearOff.shingles, v=>setTearOff({...tearOff,shingles:v}), nxt(14))}
          {row2("Ridge","Bundles", tearOff.ridge, v=>setTearOff({...tearOff,ridge:v}), nxt(15))}
          {row2("Starter","Bundles", tearOff.starter, v=>setTearOff({...tearOff,starter:v}), nxt(16))}
          {isBrava && row2("Solids","Bundles", tearOff.solids, v=>setTearOff({...tearOff,solids:v}), nxt(17))}
          {row2("OSB","Pieces", tearOff.osb, v=>setTearOff({...tearOff,osb:v}), nxt(18))}

          {sectionHeader("Delivered Material","📦")}
          {row2("Shingles","Bundles", delivered.shingles, v=>setDelivered({...delivered,shingles:v}), nxt(19))}
          {row2("Ridge","Bundles", delivered.ridge, v=>setDelivered({...delivered,ridge:v}), nxt(20))}
          {row2("Starter","Bundles", delivered.starter, v=>setDelivered({...delivered,starter:v}), nxt(21))}
          {isBrava && row2("Solids","Bundles", delivered.solids, v=>setDelivered({...delivered,solids:v}), nxt(22))}
          {row2("OSB","Pieces", delivered.osb, v=>setDelivered({...delivered,osb:v}), nxt(23))}
        </>
      ) : (
        <>
          {sectionHeader("Siding Work","🏠")}
          <div style={{ marginBottom:10 }}>
            <label style={labelStyle}>New Construction — Squares</label>
            <div style={{ display:"grid", gridTemplateColumns:"1fr 1fr", gap:8 }}>
              {numInput(sidingWork.newConSquares1, v=>setSidingWork({...sidingWork,newConSquares1:v}))}
              {numInput(sidingWork.newConSquares2, v=>setSidingWork({...sidingWork,newConSquares2:v}))}
            </div>
          </div>
          <label style={labelStyle}>Tear Off / Side</label>
          {[["Vinyl","tearOffVinyl"],["Shake","tearOffShake"],["Steel","tearOffSteel"],["LP","tearOffLP"],["Hardie","tearOffHardie"],["Board & Batton","tearOffBoardBatton"]].map(([lbl,key]) =>
            row2(lbl,"Sq", sidingWork[key], v=>setSidingWork({...sidingWork,[key]:v}))
          )}
          {row2("Drop & Carry Debris","Sq", sidingWork.dropCarry, v=>setSidingWork({...sidingWork,dropCarry:v}))}
          {row2("Bring Material Up From Road","Sq", sidingWork.bringFromRoad, v=>setSidingWork({...sidingWork,bringFromRoad:v}))}
          {row2("2 Story +","Sq", sidingWork.twoStoryPlus, v=>setSidingWork({...sidingWork,twoStoryPlus:v}))}

          {sectionHeader("Delivered Materials","📦")}
          {row2("Siding","SQ", sidingDelivered.siding, v=>setSidingDelivered({...sidingDelivered,siding:v}))}
          {row2("OSC","Pcs", sidingDelivered.osc, v=>setSidingDelivered({...sidingDelivered,osc:v}))}
          {row2("ISC","Pcs", sidingDelivered.isc, v=>setSidingDelivered({...sidingDelivered,isc:v}))}
          {row2("Drip Cap","Pcs", sidingDelivered.dripCap, v=>setSidingDelivered({...sidingDelivered,dripCap:v}))}
        </>
      )}

      <div style={{ display:"grid", gridTemplateColumns:"1fr 1fr", gap:10, marginTop:16 }}>
        <button onClick={() => setStep(2)} style={{ ...submitBtn, background:C.steelDim }}>← Back</button>
        <button onClick={() => setStep(4)} style={{ ...submitBtn, marginTop:0 }}>Next: Additional →</button>
      </div>
    </div>
  );

  // ── STEP 4: Additional work ───────────────────────────────────────────────
  if (step === 4) return (
    <div>
      <div style={{ display:"flex", gap:8, marginBottom:16, flexWrap:"wrap" }}>
        {["Type","Job","Work","Add'l","Review"].map((s,i) => (
          <div key={s} style={{ fontSize:10, fontWeight:800, color: i+1===4 ? C.red : i+1<4 ? C.success : C.steelDim,
            textTransform:"uppercase", letterSpacing:"0.06em", display:"flex", alignItems:"center", gap:4 }}>
            {i+1<4 && <span>✓</span>}{s}{i<4 && <span style={{color:C.steelDim}}>›</span>}
          </div>
        ))}
      </div>

      {isRoofing ? (
        <>
          {sectionHeader("Leftover Material","↩️")}
          {row2("Shingles","Bundles", leftover.shingles, v=>setLeftover({...leftover,shingles:v}), nxt(24))}
          {row2("Ridge","Bundles", leftover.ridge, v=>setLeftover({...leftover,ridge:v}), nxt(25))}
          {row2("Starter","Bundles", leftover.starter, v=>setLeftover({...leftover,starter:v}), nxt(26))}
          {isBrava && row2("Solids","Bundles", leftover.solids, v=>setLeftover({...leftover,solids:v}), nxt(27))}
          {row2("OSB","Pieces", leftover.osb, v=>setLeftover({...leftover,osb:v}), nxt(28))}

          {sectionHeader("Labour Items","⚙️")}
          {row2("Drop & Carry","Sq", labour.dropCarry, v=>setLabour({...labour,dropCarry:v}), nxt(29))}
          {row2("Bring Material From Road","Sq", labour.bringFromRoad, v=>setLabour({...labour,bringFromRoad:v}), nxt(30))}
          {row2("Carry Up Shingles","Sq", labour.carryUp, v=>setLabour({...labour,carryUp:v}), nxt(31))}
          {(projectType!=="timberline3") && row2("Height Charge","", labour.heightCharge, v=>setLabour({...labour,heightCharge:v}), nxt(32))}

          {sectionHeader("Additional Work","➕")}
          {row2("Replace Sky Lights","ea", labour.replaceSkyLights, v=>setLabour({...labour,replaceSkyLights:v}), nxt(33))}
          {row2("Reflash Sky Lights","ea", labour.reflashSkyLights, v=>setLabour({...labour,reflashSkyLights:v}), nxt(34))}
          {row2("Install Kickout Flashing","ea", labour.kickoutFlashing, v=>setLabour({...labour,kickoutFlashing:v}), nxt(35))}
          {row2("Cut Wall for Flashing","ft", labour.cutWall, v=>setLabour({...labour,cutWall:v}), nxt(36))}
          {row2("Install Freeze Board / Riglet","", labour.freezeBoard, v=>setLabour({...labour,freezeBoard:v}), nxt(37))}
          {row2("Close Box Vents","ea", labour.closeBoxVents, v=>setLabour({...labour,closeBoxVents:v}), nxt(38))}
          {row2("Cut & Install Box Vents","ea", labour.installBoxVents, v=>setLabour({...labour,installBoxVents:v}), nxt(39))}
          {row2("Cut & Install Ridge Vent","ft", labour.ridgeVent, v=>setLabour({...labour,ridgeVent:v}), nxt(40))}
          {row2("Build Chimney Saddle","ea", labour.chimneyDaddle, v=>setLabour({...labour,chimneyDaddle:v}), nxt(41))}
          {row2("Flash Chimney","ea", labour.flashChimney, v=>setLabour({...labour,flashChimney:v}), nxt(42))}
          {row2("Remove Chimney","ea", labour.removeChimney, v=>setLabour({...labour,removeChimney:v}), nxt(43))}
          {row2("OSB","pcs", labour.osb, v=>setLabour({...labour,osb:v}), nxt(44))}
          {row2("Replace 1x Decking","ft", labour.replace1x, v=>setLabour({...labour,replace1x:v}), nxt(45))}
          {row2("Install Bat Screen","ft", labour.batScreen, v=>setLabour({...labour,batScreen:v}), nxt(46))}
          {row2("Fascia Repair","ft", labour.fasciaRepair, v=>setLabour({...labour,fasciaRepair:v}), nxt(47))}
          {row2("Remove Gutters","ft", labour.removeGutters, v=>setLabour({...labour,removeGutters:v}), nxt(48))}
          {row2("Remove Gutter Guards","ft", labour.removeGutterGuards, v=>setLabour({...labour,removeGutterGuards:v}), nxt(49))}
        </>
      ) : (
        <>
          {sectionHeader("Leftover Materials","↩️")}
          {row2("Siding","Pcs", sidingLeftover.siding, v=>setSidingLeftover({...sidingLeftover,siding:v}))}
          {row2("OSC","Bdl", sidingLeftover.osc, v=>setSidingLeftover({...sidingLeftover,osc:v}))}
          {row2("ISC","Bdl", sidingLeftover.isc, v=>setSidingLeftover({...sidingLeftover,isc:v}))}
          {row2("Drip Cap","Pcs", sidingLeftover.dripCap, v=>setSidingLeftover({...sidingLeftover,dripCap:v}))}

          {sectionHeader("Additional Materials Required","📦")}
          {row2("Siding","Bdl", sidingAdditional.siding, v=>setSidingAdditional({...sidingAdditional,siding:v}))}
          {row2("OSC","Bdl", sidingAdditional.osc, v=>setSidingAdditional({...sidingAdditional,osc:v}))}
          {row2("ISC","Bdl", sidingAdditional.isc, v=>setSidingAdditional({...sidingAdditional,isc:v}))}
          {row2("Drip Cap","Pcs", sidingAdditional.dripCap, v=>setSidingAdditional({...sidingAdditional,dripCap:v}))}

          {sectionHeader("Labour Items","⚙️")}
          {[["Remove Fascia - Aluminum","LF","removeFasciaAlum"],["Remove Wooden Fascia","LF","removeWoodenFascia"],
            ["Install Fascia - Aluminum","LF","installFasciaAlum"],["Install Fascia - LP","LF","installFasciaLP"],
            ["Install Fascia - Custom Bent","LF","installFasciaCustom"],["Install Fascia - Wood","LF","installFasciaWood"],
            ["Remove Soffit - Wood","LF","removeSoffitWood"],["Remove Soffit - Aluminum","LF","removeSoffitAlum"],
            ["Install Soffit - Aluminum","LF","installSoffitAlum"],["Light Fixtures","ea","lightFixtures"],
            ["Flashing","LF","flashing"],["Door Wrap - Single","ea","doorWrapSingle"],
            ["Door Wrap - Double","ea","doorWrapDouble"],["Door Wrap - Triple or Patio","ea","doorWrapTriple"],
            ["Trim 1–2 Inch","LF","trim12"],["Trim 3–4 Inch","LF","trim34"],["Above 4 Inch Trim","LF","trimAbove4"],
            ["Replace Plywood Sheathing","Sheet","replacePlywood"],["Shutters (Pair)","ea","shutters"],
            ["Corner Boxes","ea","cornerBoxes"],
          ].map(([lbl,unit,key]) => row2(lbl,unit,sidingLabour[key],v=>setSidingLabour({...sidingLabour,[key]:v})))}

          {sectionHeader("Additional Items","➕")}
          {[["OSC","osc"],["Siding","siding"],["Aluminum J-Channel","jChannel"],["Batten Strips","battenStrips"],
            ["Tyvek","tyvek"],["F-Channel","fChannel"],["Soffit","soffit"],["Fascia","fascia"],
            ["Bird Boxes","birdBoxes"],["Garage Door Wrap 2-Car","garageDoor"],
          ].map(([lbl,key]) => (
            <div key={key} style={fieldGroup}>
              <label style={labelStyle}>{lbl}</label>
              <input style={inputStyle} placeholder="Qty / notes" value={sidingItems[key]} onChange={e=>setSidingItems({...sidingItems,[key]:e.target.value})} />
            </div>
          ))}
        </>
      )}

      <div style={fieldGroup}>
        <label style={labelStyle}>Notes</label>
        <textarea style={{...inputStyle, minHeight:80, resize:"vertical"}} placeholder="Any additional notes..."
          value={notes} onChange={e=>setNotes(e.target.value)} />
      </div>

      <div style={{ display:"grid", gridTemplateColumns:"1fr 1fr", gap:10, marginTop:8 }}>
        <button onClick={() => setStep(3)} style={{ ...submitBtn, background:C.steelDim }}>← Back</button>
        <button onClick={() => setStep(5)} style={{ ...submitBtn, marginTop:0 }}>Review →</button>
      </div>
    </div>
  );

  // ── STEP 5: Review & submit ───────────────────────────────────────────────
  const summaryRow = (label, val) => val && val !== "0" ? (
    <div style={{ display:"flex", justifyContent:"space-between", padding:"7px 0",
      borderBottom:`1px solid ${C.border}`, fontSize:13 }}>
      <span style={{ color:C.steelLight }}>{label}</span>
      <span style={{ color:C.white, fontWeight:700 }}>{val}</span>
    </div>
  ) : null;

  return (
    <div>
      <div style={{ display:"flex", gap:8, marginBottom:16, flexWrap:"wrap" }}>
        {["Type","Job","Work","Add'l","Review"].map((s,i) => (
          <div key={s} style={{ fontSize:10, fontWeight:800, color: i+1===5 ? C.red : C.success,
            textTransform:"uppercase", letterSpacing:"0.06em", display:"flex", alignItems:"center", gap:4 }}>
            {i+1<5 && <span>✓</span>}{s}{i<4 && <span style={{color:C.steelDim}}>›</span>}
          </div>
        ))}
      </div>

      <div style={{ background:C.card, border:`1px solid ${C.border}`, borderRadius:14, padding:16, marginBottom:16 }}>
        {sectionHeader("Summary","📋")}
        {summaryRow("Project Type", PROJECT_TYPES.find(p=>p.id===projectType)?.label)}
        {summaryRow("Customer", job.customer)}
        {summaryRow("Address", job.address)}
        {summaryRow("Supervisor", job.supervisor)}
        {summaryRow("Crew", job.crew)}
        {isRoofing && summaryRow("Pitch", roofWork.pitch)}
        {isRoofing && summaryRow("Total Squares", roofWork.totalSquares)}
        {isRoofing && summaryRow("Layers", roofWork.layers)}
        {notes && summaryRow("Notes", notes)}
      </div>

      <div style={{ fontSize:12, color:C.steelLight, marginBottom:16, lineHeight:1.6,
        background:`${C.warning}18`, border:`1px solid ${C.warning}33`, borderRadius:10, padding:"10px 14px" }}>
        ⚠️ Review all details above before submitting. Once submitted this will sync to Google Sheets.
      </div>

      <div style={{ display:"grid", gridTemplateColumns:"1fr 1fr", gap:10 }}>
        <button onClick={() => setStep(4)} style={{ ...submitBtn, background:C.steelDim }}>← Edit</button>
        <button onClick={handleSubmit} disabled={submitting}
          style={{ ...submitBtn, background: submitting ? C.steelDim : C.red,
            cursor: submitting ? "default" : "pointer", marginTop:0,
            display:"flex", alignItems:"center", justifyContent:"center", gap:8 }}>
          {submitting ? "Submitting..." : "✓ Submit Roof Close Out"}
        </button>
      </div>
    </div>
  );
};


// ── Shared submit button style ─────────────────────────────────────────────
const submitBtn = {
  width:"100%", padding:"15px 0", background:C.red, border:"none", borderRadius:10,
  color:"#fff", fontSize:15, fontWeight:800, letterSpacing:"0.06em", textTransform:"uppercase",
  cursor:"pointer", marginTop:8,
};

// ── Success Toast ──────────────────────────────────────────────────────────
const Toast = ({ msg, onClose }) => (
  <div style={{ position:"fixed", bottom:90, left:"50%", transform:"translateX(-50%)", background:C.success, color:"#fff",
    padding:"12px 24px", borderRadius:40, fontWeight:700, fontSize:14, zIndex:999, display:"flex", alignItems:"center", gap:8, boxShadow:"0 4px 24px rgba(0,0,0,0.4)", whiteSpace:"nowrap" }}>
    <Icon name="check" size={16} color="#fff" /> {msg}
  </div>
);

// ── Main App ───────────────────────────────────────────────────────────────
export default function App() {
  const [tab, setTab] = useState("dashboard");
  const [activeForm, setActiveForm] = useState(null);
  const [submissions, setSubmissions] = useState([
    { id:1, form:"Job Site Checklist", techName:"Mike R.", date:"2025-04-17", jobAddress:"4821 Maple Dr", time:"8:14 AM" },
    { id:2, form:"Time Tracking", techName:"Jake T.", date:"2025-04-17", jobAddress:"1203 Oak Ave", time:"5:02 PM" },
    { id:3, form:"Fuel Capture", techName:"Chris L.", date:"2025-04-16", vehicle:"Truck 2", time:"3:45 PM" },
    { id:4, form:"Customer Follow-Up", techName:"Mike R.", date:"2025-04-16", customerName:"Sarah M.", time:"4:30 PM" },
  ]);

  // ── Track form usage count per form id ────────────────────────────────────
  const [formUsage, setFormUsage] = useState({
    checklist: 14,
    time: 12,
    fuel: 9,
    customer: 6,
    tools: 2,
  });
  // ── Messaging state ───────────────────────────────────────────────────────
  const [msgTab, setMsgTab] = useState("announcements"); // announcements | groups | dms
  const [activeChannel, setActiveChannel] = useState(null); // { type, id, name }
  const [newMsg, setNewMsg] = useState("");
  const [showNewGroup, setShowNewGroup] = useState(false);
  const [newGroupName, setNewGroupName] = useState("");

  // ── Request notification permission on mount ──────────────────────────────
  useEffect(() => {
    if ("Notification" in window && Notification.permission === "default") {
      Notification.requestPermission();
    }
  }, []);

  // ── Fire a notification for any new incoming message ─────────────────────
  const fireNotification = (title, body) => {
    if ("Notification" in window && Notification.permission === "granted") {
      new Notification(title, {
        body,
        icon: "https://maps.app.goo.gl/bxnQbi5m3h6QKQzZ9", // placeholder — swap for app icon URL
        badge: "https://maps.app.goo.gl/bxnQbi5m3h6QKQzZ9",
        tag: "ahp-message",
      });
    }
  };

  const ONE_MONTH_AGO = Date.now() - 30 * 24 * 60 * 60 * 1000;

  const [announcements, setAnnouncements] = useState([
    { id:1, author:"Cory", avatar:"C", text:"All crew — submit your time logs by 6pm every day. No exceptions!", time:"Today 9:00 AM", created: Date.now() },
    { id:2, author:"Cory", avatar:"C", text:"Safety reminder: hard hats required on all sites starting this week. Inspections will happen.", time:"Yesterday 8:30 AM", created: Date.now() - 86400000 },
  ]);

  const [groups, setGroups] = useState([
    { id:"roofing", name:"Roofing Team", avatar:"🏠", members:["Cory","Mike R.","Jake T."], messages:[
      { id:1, author:"Cory", avatar:"C", text:"Highland job starts Monday 7am. Make sure materials are staged Sunday.", time:"Yesterday 4:00 PM", created: Date.now()-86400000 },
      { id:2, author:"Mike R.", avatar:"M", text:"Got it, I'll be there early to check the delivery.", time:"Yesterday 4:15 PM", created: Date.now()-86300000 },
    ]},
    { id:"siding", name:"Siding Crew", avatar:"🪟", members:["Cory","Chris L.","Derek S."], messages:[
      { id:1, author:"Derek S.", avatar:"D", text:"We're about 3 squares short on the Oak Ave job, need more LP.", time:"Today 11:20 AM", created: Date.now()-3600000 },
    ]},
  ]);

  const [dms, setDms] = useState([
    { id:"mike", name:"Mike R.", avatar:"M", messages:[
      { id:1, author:"Mike R.", avatar:"M", text:"Hey Cory, can I swap shifts on Thursday?", time:"Today 8:45 AM", created: Date.now()-7200000 },
      { id:2, author:"You", avatar:"Y", text:"Yeah that works, just make sure Jake knows.", time:"Today 8:52 AM", created: Date.now()-7100000 },
    ]},
    { id:"jake", name:"Jake T.", avatar:"J", messages:[
      { id:1, author:"Jake T.", avatar:"J", text:"Truck 3 needs an oil change before next week's jobs.", time:"Yesterday 2:10 PM", created: Date.now()-100000000 },
    ]},
    { id:"chris", name:"Chris L.", avatar:"C2", messages:[] },
    { id:"derek", name:"Derek S.", avatar:"D", messages:[] },
  ]);

  const isManager = true; // Will be tied to login later

  const sendChannelMessage = () => {
    if (!newMsg.trim() || !activeChannel) return;
    const msg = { id: Date.now(), author:"You", avatar:"Y", text:newMsg, time: new Date().toLocaleTimeString([],{hour:"2-digit",minute:"2-digit"}), created: Date.now() };
    if (activeChannel.type === "announcement") {
      setAnnouncements(prev => [...prev, msg]);
      fireNotification("📢 New Announcement", newMsg);
    } else if (activeChannel.type === "group") {
      setGroups(prev => prev.map(g => g.id===activeChannel.id ? {...g, messages:[...g.messages, msg]} : g));
      fireNotification(`👥 ${activeChannel.name}`, newMsg);
    } else if (activeChannel.type === "dm") {
      setDms(prev => prev.map(d => d.id===activeChannel.id ? {...d, messages:[...d.messages, msg]} : d));
      fireNotification(`💬 ${activeChannel.name}`, newMsg);
    }
    setNewMsg("");
  };

  const createGroup = () => {
    if (!newGroupName.trim()) return;
    setGroups(prev => [...prev, { id: Date.now().toString(), name:newGroupName, avatar:"👥", members:["Cory"], messages:[] }]);
    setNewGroupName("");
    setShowNewGroup(false);
  };

  const [toast, setToast] = useState(null);

  // ── Ask a Pro state ──────────────────────────────────────────────────────
  const GDRIVE_LINK = ""; // Paste your Google Drive folder link here
  const [proQuestion, setProQuestion] = useState("");
  const [proPhotos, setProPhotos] = useState([]);   // array of { dataUrl, base64, mimeType }
  const [proLoading, setProLoading] = useState(false);
  const [proAnswer, setProAnswer] = useState(null);
  const [proQueue, setProQueue] = useState([
    { id:1, author:"Jake T.", question:"What's the correct overlap for ridge cap shingles on a 6/12 pitch?", photos:[], status:"answered", answer:"Standard ridge cap overlap is 5 inches. On a 6/12 pitch make sure you're nailing 1\" from each end. — Cory", time:"Yesterday" },
    { id:2, author:"Chris L.", question:"Do we have a spec sheet for the Clopay coiling door springs?", photos:[], status:"pending", time:"2h ago" },
  ]);

  // Read a single File into a photo object
  const readFile = (file) => new Promise((resolve) => {
    const reader = new FileReader();
    reader.onload = (ev) => {
      const dataUrl = ev.target.result;
      resolve({ dataUrl, base64: dataUrl.split(",")[1], mimeType: file.type || "image/jpeg" });
    };
    reader.readAsDataURL(file);
  });

  // Handle multiple file selection — appends to existing photos
  const handlePhotoSelect = async (e) => {
    const files = Array.from(e.target.files || []);
    if (!files.length) return;
    const newPhotos = await Promise.all(files.map(readFile));
    setProPhotos(prev => [...prev, ...newPhotos]);
    e.target.value = ""; // reset so same files can be re-selected if needed
  };

  const removePhoto = (idx) => setProPhotos(prev => prev.filter((_, i) => i !== idx));

  const askPro = async () => {
    if (!proQuestion.trim() && proPhotos.length === 0) return;
    setProLoading(true);
    setProAnswer(null);
    const q = proQuestion;
    const photos = proPhotos;
    // Add to manager queue
    setProQueue(prev => [{ id: prev.length+1, author:"You", question: q || "(Photos only)", photos: photos.map(p => p.dataUrl), status:"pending", time:"Just now" }, ...prev]);
    try {
      // Build message — all images first, then text
      const userContent = [];
      photos.forEach(p => {
        userContent.push({ type:"image", source:{ type:"base64", media_type: p.mimeType, data: p.base64 } });
      });
      const photoNote = photos.length > 1 ? `I've attached ${photos.length} photos.` : photos.length === 1 ? "I've attached a photo." : "";
      userContent.push({ type:"text", text: [photoNote, q || (photos.length ? "Please help me identify the problem and advise on the best fix." : "")].filter(Boolean).join(" My question is: ") });

      const res = await fetch("https://api.anthropic.com/v1/messages", {
        method:"POST",
        headers:{ "Content-Type":"application/json" },
        body: JSON.stringify({
          model:"claude-sonnet-4-20250514",
          max_tokens:1000,
          system:`You are the internal field support assistant for Advantage Home Pros, a premium home improvement company in Minnesota specializing in roofing, gutters, garage doors, and siding.

Your job is to help field technicians troubleshoot issues and answer questions quickly. If images are provided, analyze each one carefully — describe what you see, identify any visible issues, and give practical guidance.

${GDRIVE_LINK ? `The company's internal training library is located at: ${GDRIVE_LINK} — reference it when relevant.` : "The company's internal training library has not been linked yet — note this when relevant."}

Guidelines:
- If photos are provided, briefly describe what you see before answering
- Answer clearly and practically — these are tradespeople in the field
- Lead with the direct answer, then explain
- If you reference a training doc or procedure, say so clearly
- If you're not certain, say so and recommend they wait for a manager response
- Keep answers concise and mobile-friendly
- End every answer with: "⚑ Question also sent to your manager for review."`,
          messages:[{ role:"user", content: userContent }]
        })
      });
      const data = await res.json();
      const text = data.content?.find(b=>b.type==="text")?.text || "I couldn't find a clear answer. Your question has been sent to your manager.";
      setProAnswer({ text, source: GDRIVE_LINK ? "training+web" : "web", photoCount: photos.length });
    } catch {
      setProAnswer({ text:"Couldn't connect right now. Your question has been sent to your manager for a direct response.", source:"error", photoCount:0 });
    }
    setProLoading(false);
    setProQuestion("");
    setProPhotos([]);
  };

  const PAYLOCITY_URL = "https://access.paylocity.com";
  const SHEETS_URL = "";

  // ── Leaderboard & contest state ───────────────────────────────────────────
  const [leaderboard] = useState({
    revenuePerHour: [
      { name:"Mike R.",    avatar:"MR", value:"$94/hr",  rank:1 },
      { name:"Jake T.",    avatar:"JT", value:"$87/hr",  rank:2 },
      { name:"Chris L.",   avatar:"CL", value:"$81/hr",  rank:3 },
      { name:"Derek S.",   avatar:"DS", value:"$76/hr",  rank:4 },
    ],
    reviews: [
      { name:"Mike R.",    avatar:"MR", value:14,  rank:1 },
      { name:"Derek S.",   avatar:"DS", value:11,  rank:2 },
      { name:"Jake T.",    avatar:"JT", value:9,   rank:3 },
      { name:"Chris L.",   avatar:"CL", value:6,   rank:4 },
    ],
    contest: {
      title:"🪧 Yard Sign Challenge",
      period:"April 2025",
      entries: [
        { name:"Chris L.",  avatar:"CL", value:18, rank:1 },
        { name:"Jake T.",   avatar:"JT", value:14, rank:2 },
        { name:"Mike R.",   avatar:"MR", value:11, rank:3 },
        { name:"Derek S.",  avatar:"DS", value:7,  rank:4 },
      ],
    },
  });
  const [activeLbTab, setActiveLbTab] = useState("revenue"); // revenue | reviews | contest
  const [showFullLb, setShowFullLb] = useState(null);

  const formsList = [
    { id:"checklist", label:"Job Site Checklist", icon:"checklist", desc:"Pre-job safety & site inspection" },
    { id:"fuel", label:"Fuel Capture", icon:"fuel", desc:"Log fuel usage & costs" },
    { id:"tools", label:"Tool Tracking", icon:"tools", desc:"Track tools in/out of job site" },
    { id:"time", label:"Time Tracking", icon:"clock", desc:"Powered by Paylocity", isLink:true, url: PAYLOCITY_URL },
    { id:"customer", label:"Customer Follow-Up", icon:"customer", desc:"Request a Google review via text" },
    { id:"perdiem", label:"Per Diem", icon:"perdiem", desc:"Submit overnight travel for pay" },
    { id:"yardsign", label:"Yard Sign", icon:"yardsign", desc:"Log a sign placement + photo" },
    { id:"receipt", label:"Receipt Capture", icon:"receipt", desc:"Submit receipts for reimbursement" },
    { id:"paysheet", label:"Roof Close Out", icon:"paysheet", desc:"Roofing & siding supervisor close out" },
  ];

  const handleSubmit = (data) => {
    setSubmissions(prev => [{ id: prev.length+1, ...data, time: new Date().toLocaleTimeString([], {hour:"2-digit",minute:"2-digit"}) }, ...prev]);
    // Increment usage for this form
    const formId = formsList.find(f => f.label === data.form)?.id;
    if (formId) setFormUsage(prev => ({ ...prev, [formId]: (prev[formId] || 0) + 1 }));
    setActiveForm(null);
    setToast(`${data.form} submitted!`);
    setTimeout(() => setToast(null), 2800);
    setTab("dashboard");
  };

  const sendMessage = () => sendChannelMessage();

  const formColors = { "Job Site Checklist":"#3B82F6", "Fuel Capture":"#F59E0B", "Tool Tracking":"#8B5CF6", "Time Tracking":C.red, "Customer Follow-Up":C.success };

  // ── Weather widget ────────────────────────────────────────────────────────
  const [weather, setWeather] = useState(null);
  const [weatherLoading, setWeatherLoading] = useState(true);

  const weatherIcon = (code) => {
    if (code === 0 || code === 1) return "☀️";
    if (code <= 3) return "⛅";
    if (code <= 48) return "🌫️";
    if (code <= 55) return "🌦️";
    if (code <= 67) return "🌧️";
    if (code <= 77) return "❄️";
    if (code <= 82) return "🌦️";
    if (code <= 99) return "⛈️";
    return "🌡️";
  };

  const weatherDesc = (code) => {
    if (code === 0) return "Clear";
    if (code === 1) return "Mostly Clear";
    if (code === 2) return "Partly Cloudy";
    if (code === 3) return "Overcast";
    if (code <= 48) return "Fog";
    if (code <= 55) return "Drizzle";
    if (code <= 67) return "Rain";
    if (code <= 77) return "Snow";
    if (code <= 82) return "Showers";
    if (code <= 99) return "Thunderstorm";
    return "—";
  };

  // Fetch weather on mount using browser geolocation + Open-Meteo (free, no key needed)
  useEffect(() => {
    if (!navigator.geolocation) { setWeatherLoading(false); return; }
    navigator.geolocation.getCurrentPosition(
      async ({ coords }) => {
        try {
          const url = `https://api.open-meteo.com/v1/forecast?latitude=${coords.latitude}&longitude=${coords.longitude}&current=temperature_2m,weathercode,windspeed_10m,apparent_temperature&temperature_unit=fahrenheit&windspeed_unit=mph&timezone=auto`;
          const res = await fetch(url);
          const json = await res.json();
          const c = json.current;
          // Reverse geocode city name
          const geoRes = await fetch(`https://nominatim.openstreetmap.org/reverse?lat=${coords.latitude}&lon=${coords.longitude}&format=json`);
          const geo = await geoRes.json();
          const city = geo.address?.city || geo.address?.town || geo.address?.village || geo.address?.county || "Your Location";
          setWeather({
            temp: Math.round(c.temperature_2m),
            feels: Math.round(c.apparent_temperature),
            wind: Math.round(c.windspeed_10m),
            code: c.weathercode,
            city,
          });
        } catch { setWeather(null); }
        setWeatherLoading(false);
      },
      () => setWeatherLoading(false),
      { timeout: 8000 }
    );
  }, []);

  // ── If a form is open ────────────────────────────────────────────────────
  if (activeForm) {
    const formDef = formsList.find(f => f.id === activeForm);
    // Paylocity link — open externally, don't render a form
    if (formDef?.isLink) {
      window.open(formDef.url, "_blank");
      setActiveForm(null);
      return null;
    }
    const FormComponent = { checklist:JobSiteChecklist, fuel:FuelCapture, tools:ToolTracking, customer:CustomerFollowUp, perdiem:PerDiem, yardsign:YardSign, receipt:ReceiptCapture, paysheet:PaySheet }[activeForm];
    const extraProps = activeForm === "perdiem" ? { sheetsUrl: SHEETS_URL } : activeForm === "paysheet" ? { sheetsUrl: SHEETS_URL } : {};
    return (
      <div style={{ background:C.black, minHeight:"100vh", fontFamily:"'DM Sans', 'Segoe UI', sans-serif", color:C.white }}>
        <div style={{ background:C.charcoal, padding:"12px 20px", display:"flex", alignItems:"center", gap:14, borderBottom:`1px solid ${C.border}`, position:"sticky", top:0, zIndex:10 }}>
          <button onClick={() => setActiveForm(null)} style={{ background:"none", border:"none", cursor:"pointer", padding:4, display:"flex", alignItems:"center" }}>
            <Icon name="chevronLeft" size={22} color={C.steelLight} />
          </button>
          <AdvantageLogo height={28} />
          <div style={{ marginLeft:"auto", display:"flex", alignItems:"center", gap:8 }}>
            <Icon name={formDef.icon} size={16} color={C.red} />
            <span style={{ fontSize:12, fontWeight:700, color:C.steelLight, textTransform:"uppercase", letterSpacing:"0.06em" }}>{formDef.label}</span>
          </div>
        </div>
        <div style={{ padding:"20px 20px 100px" }}>
          <FormComponent onSubmit={handleSubmit} {...extraProps} />
        </div>
      </div>
    );
  }

  // ── Main shell ───────────────────────────────────────────────────────────
  return (
    <div style={{ background:C.black, minHeight:"100vh", maxWidth:480, margin:"0 auto", fontFamily:"'DM Sans', 'Segoe UI', sans-serif", color:C.white, position:"relative" }}>

      {/* Header */}
      <div style={{ background:C.charcoal, borderBottom:`1px solid ${C.border}`, position:"sticky", top:0, zIndex:10 }}>
        {/* Logo row */}
        <div style={{ padding:"12px 20px", display:"flex", alignItems:"center", justifyContent:"space-between" }}>
          <AdvantageLogo height={36} />
          <div style={{ display:"flex", alignItems:"center", gap:8 }}>
            <div style={{ background:`${C.red}22`, border:`1px solid ${C.red}44`, borderRadius:20, padding:"4px 10px", fontSize:11, color:C.red, fontWeight:700 }}>FIELD</div>
            <button style={{ background:"none", border:"none", cursor:"pointer", position:"relative" }}>
              <Icon name="bell" size={20} color={C.steelLight} />
              <div style={{ position:"absolute", top:0, right:0, width:8, height:8, background:C.red, borderRadius:"50%", border:`2px solid ${C.charcoal}` }} />
            </button>
          </div>
        </div>
        {/* Weather strip */}
        <div style={{ borderTop:`1px solid ${C.border}`, padding:"8px 20px", display:"flex", alignItems:"center", justifyContent:"space-between", background:"#161616" }}>
          {weatherLoading ? (
            <div style={{ fontSize:11, color:C.steelLight }}>Fetching weather...</div>
          ) : weather ? (
            <>
              <div style={{ display:"flex", alignItems:"center", gap:8 }}>
                <span style={{ fontSize:22, lineHeight:1 }}>{weatherIcon(weather.code)}</span>
                <div>
                  <div style={{ fontSize:13, fontWeight:800, color:C.white, lineHeight:1 }}>
                    {weather.temp}°F
                    <span style={{ fontSize:11, fontWeight:500, color:C.steelLight, marginLeft:6 }}>{weatherDesc(weather.code)}</span>
                  </div>
                  <div style={{ fontSize:10, color:C.steelLight, marginTop:2 }}>{weather.city}</div>
                </div>
              </div>
              <div style={{ display:"flex", gap:14 }}>
                <div style={{ textAlign:"center" }}>
                  <div style={{ fontSize:10, color:C.steelLight, textTransform:"uppercase", letterSpacing:"0.06em" }}>Feels</div>
                  <div style={{ fontSize:12, fontWeight:700, color:C.white }}>{weather.feels}°</div>
                </div>
                <div style={{ textAlign:"center" }}>
                  <div style={{ fontSize:10, color:C.steelLight, textTransform:"uppercase", letterSpacing:"0.06em" }}>Wind</div>
                  <div style={{ fontSize:12, fontWeight:700, color:C.white }}>{weather.wind} mph</div>
                </div>
              </div>
            </>
          ) : (
            <div style={{ fontSize:11, color:C.steelLight }}>Weather unavailable — allow location access to enable</div>
          )}
        </div>
      </div>

      {/* Tab Content */}
      <div style={{ paddingBottom:80 }}>

        {/* ── DASHBOARD ── */}
        {tab === "dashboard" && (
          <div style={{ padding:"20px" }}>
            <div style={{ marginBottom:20 }}>
              <div style={{ fontSize:11, color:C.steelLight, fontWeight:700, textTransform:"uppercase", letterSpacing:"0.1em", marginBottom:4 }}>
                {new Date().toLocaleDateString("en-US",{weekday:"long",month:"long",day:"numeric"})}
              </div>
              <div style={{ fontSize:22, fontWeight:900 }}>Good morning 👋</div>
            </div>

            {/* ── Leaderboard ── */}
            {(() => {
              const categories = [
                { id:"revenue",  emoji:"💰", label:"Rev/Hr",  unit:"",       data: leaderboard.revenuePerHour },
                { id:"reviews",  emoji:"⭐", label:"Reviews", unit:" ⭐",     data: leaderboard.reviews },
                { id:"contest",  emoji:"🏆", label: leaderboard.contest.title.replace("🪧 ",""), unit:" signs", data: leaderboard.contest.entries },
              ];
              const medalEmoji  = ["🥇","🥈","🥉"];
              const medalBg     = [`${C.warning}22`, `${C.steelDim}44`, `#CD7F3222`];
              const medalBorder = [`${C.warning}55`, `${C.steelLight}33`, `#CD7F3244`];
              const medalColor  = [C.warning, C.steelLight, "#CD7F32"];

              return (
                <div style={{ marginBottom:20 }}>
                  <div style={{ display:"flex", justifyContent:"space-between", alignItems:"center", marginBottom:10 }}>
                    <span style={{ fontWeight:800, fontSize:14 }}>Leaderboard</span>
                    <span style={{ fontSize:10, color:C.steelLight, fontWeight:600 }}>{leaderboard.contest.period}</span>
                  </div>

                  {/* Three tiles side by side */}
                  <div style={{ display:"grid", gridTemplateColumns:"1fr 1fr 1fr", gap:8, marginBottom:8 }}>
                    {categories.map(cat => {
                      const leader = cat.data[0];
                      const isOpen = showFullLb === cat.id;
                      return (
                        <button key={cat.id}
                          onClick={() => setShowFullLb(v => v === cat.id ? null : cat.id)}
                          style={{ background: isOpen ? `${C.red}18` : C.card,
                            border:`1px solid ${isOpen ? C.red+"66" : C.border}`,
                            borderRadius:14, padding:"12px 6px 10px",
                            display:"flex", flexDirection:"column", alignItems:"center",
                            gap:5, cursor:"pointer", textAlign:"center", position:"relative" }}>
                          <span style={{ fontSize:18, lineHeight:1 }}>{cat.emoji}</span>
                          <div style={{ fontSize:9, fontWeight:800, color: isOpen ? C.red : C.steelLight,
                            textTransform:"uppercase", letterSpacing:"0.07em" }}>{cat.label}</div>
                          <div style={{ fontSize:11, fontWeight:900, color:C.warning }}>🥇 {leader.name.split(" ")[0]}</div>
                          <div style={{ fontSize:13, fontWeight:900, color:C.white }}>{leader.value}{cat.unit}</div>
                          <div style={{ fontSize:9, color: isOpen ? C.red : C.steelLight, marginTop:1 }}>
                            {isOpen ? "▲" : "▼"}
                          </div>
                        </button>
                      );
                    })}
                  </div>

                  {/* Expanded panel — shows whichever tile was tapped */}
                  {showFullLb && (() => {
                    const cat = categories.find(c => c.id === showFullLb);
                    return (
                      <div style={{ background:C.card, border:`1px solid ${C.red}44`,
                        borderRadius:12, overflow:"hidden", marginTop:4 }}>
                        {/* Panel header */}
                        <div style={{ padding:"10px 16px", borderBottom:`1px solid ${C.border}`,
                          display:"flex", justifyContent:"space-between", alignItems:"center" }}>
                          <span style={{ fontSize:13, fontWeight:900, color:C.white }}>
                            {cat.emoji} {cat.label} Rankings
                          </span>
                          {showFullLb === "contest" && (
                            <span style={{ fontSize:10, color:C.steelLight }}>{leaderboard.contest.period}</span>
                          )}
                        </div>
                        {/* All rows */}
                        {cat.data.map((entry, i) => (
                          <div key={entry.name} style={{ display:"flex", alignItems:"center", gap:12,
                            padding:"11px 16px",
                            borderBottom: i < cat.data.length-1 ? `1px solid ${C.border}` : "none",
                            background: i===0 ? `${C.warning}08` : "transparent" }}>
                            <div style={{ width:26, textAlign:"center", flexShrink:0 }}>
                              {i < 3
                                ? <span style={{ fontSize:18 }}>{medalEmoji[i]}</span>
                                : <span style={{ fontSize:12, fontWeight:800, color:C.steelLight }}>#{i+1}</span>}
                            </div>
                            <div style={{ width:32, height:32, borderRadius:9, flexShrink:0,
                              background: i < 3 ? medalBg[i] : C.steelDim,
                              border:`1px solid ${i < 3 ? medalBorder[i] : "transparent"}`,
                              display:"flex", alignItems:"center", justifyContent:"center",
                              fontSize:11, fontWeight:900, color: i < 3 ? medalColor[i] : C.white }}>
                              {entry.avatar}
                            </div>
                            <div style={{ flex:1 }}>
                              <div style={{ fontSize:13, fontWeight:800, color: i===0 ? C.white : C.steelLight }}>
                                {entry.name}
                              </div>
                              {i===0 && <div style={{ fontSize:10, color:C.warning, fontWeight:700 }}>🔥 Leader</div>}
                            </div>
                            <div style={{ fontSize:15, fontWeight:900, color: i < 3 ? medalColor[i] : C.steelLight }}>
                              {entry.value}
                              <span style={{ fontSize:9, color:C.steelLight, fontWeight:600 }}>{cat.unit}</span>
                            </div>
                          </div>
                        ))}
                      </div>
                    );
                  })()}
                </div>
              );
            })()}

            {/* My Forms — recently used only */}
            {(() => {
              const recentlyUsed = [...formsList]
                .filter(f => (formUsage[f.id] || 0) > 0)
                .sort((a,b) => (formUsage[b.id]||0) - (formUsage[a.id]||0))
                .slice(0, 8);
              return (
                <div>
                  <div style={{ marginBottom:12, display:"flex", justifyContent:"space-between", alignItems:"center" }}>
                    <span style={{ fontWeight:800, fontSize:14 }}>My Forms</span>
                    <button onClick={() => setTab("forms")}
                      style={{ background:"none", border:"none", cursor:"pointer", fontSize:11, color:C.red, fontWeight:700 }}>
                      All Forms →
                    </button>
                  </div>

                  {recentlyUsed.length > 0 ? (
                    <div style={{ display:"grid", gridTemplateColumns:"repeat(3, 1fr)", gap:10 }}>
                      {recentlyUsed.map(f => (
                        <button key={f.id} onClick={() => f.isLink ? window.open(f.url, "_blank") : setActiveForm(f.id)}
                          style={{ background:C.card, border:`1px solid ${f.isLink ? C.red+"44" : C.border}`,
                            borderRadius:14, padding:"14px 8px 12px",
                            display:"flex", flexDirection:"column", alignItems:"center", justifyContent:"center",
                            gap:8, cursor:"pointer", aspectRatio:"1", position:"relative", overflow:"hidden" }}>
                          {formUsage[f.id] >= 10 && (
                            <div style={{ position:"absolute", inset:0, background:`${C.red}08`, pointerEvents:"none" }} />
                          )}
                          <div style={{ width:40, height:40, borderRadius:12, background:`${C.red}18`,
                            border:`1px solid ${C.red}33`, display:"flex", alignItems:"center", justifyContent:"center" }}>
                            <Icon name={f.icon} size={20} color={C.red} />
                          </div>
                          <div style={{ fontSize:10, fontWeight:800, color:C.white, textAlign:"center", lineHeight:1.3 }}>
                            {f.label}
                          </div>
                          {f.isLink && (
                            <div style={{ position:"absolute", top:6, right:6, width:6, height:6, background:C.red, borderRadius:"50%" }} />
                          )}
                        </button>
                      ))}
                    </div>
                  ) : (
                    <div style={{ background:C.card, border:`1px solid ${C.border}`, borderRadius:14,
                      padding:"28px 20px", textAlign:"center" }}>
                      <div style={{ fontSize:28, marginBottom:8 }}>📋</div>
                      <div style={{ fontSize:14, fontWeight:800, color:C.white, marginBottom:4 }}>No forms used yet</div>
                      <div style={{ fontSize:12, color:C.steelLight, marginBottom:16, lineHeight:1.5 }}>
                        Forms you use will appear here for quick access.
                      </div>
                      <button onClick={() => setTab("forms")}
                        style={{ background:C.red, border:"none", borderRadius:10, padding:"10px 20px",
                          color:"#fff", fontSize:13, fontWeight:800, cursor:"pointer" }}>
                        Browse All Forms
                      </button>
                    </div>
                  )}
                </div>
              );
            })()}
          </div>
        )}

        {/* ── FORMS ── */}
        {tab === "forms" && (
          <div style={{ padding:"20px" }}>
            <div style={{ fontWeight:900, fontSize:18, marginBottom:4 }}>Submit a Form</div>
            <div style={{ fontSize:13, color:C.steelLight, marginBottom:20 }}>Tap any form below to fill it out</div>
            <div style={{ display:"flex", flexDirection:"column", gap:10 }}>
              {formsList.map(f => (
                <button key={f.id} onClick={() => setActiveForm(f.id)}
                  style={{ background: f.isLink ? `${C.red}0A` : C.card, border:`1px solid ${f.isLink ? C.red+"44" : C.border}`, borderRadius:14, padding:"16px 18px",
                    display:"flex", alignItems:"center", gap:14, cursor:"pointer", textAlign:"left", width:"100%" }}>
                  <div style={{ width:44, height:44, borderRadius:12, background:`${f.isLink ? C.red : C.red}18`, border:`1px solid ${C.red}33`, display:"flex", alignItems:"center", justifyContent:"center", flexShrink:0 }}>
                    <Icon name={f.icon} size={20} color={C.red} />
                  </div>
                  <div style={{ flex:1 }}>
                    <div style={{ fontWeight:800, fontSize:14, color:C.white, display:"flex", alignItems:"center", gap:8 }}>
                      {f.label}
                      {f.isLink && (
                        <span style={{ fontSize:9, fontWeight:900, background: f.id==="customer" ? "#4285F4" : C.red, color:"#fff", borderRadius:4,
                          padding:"2px 6px", letterSpacing:"0.08em", textTransform:"uppercase" }}>
                          {f.id==="customer" ? "GOOGLE" : "PAYLOCITY"}
                        </span>
                      )}
                    </div>
                    <div style={{ fontSize:12, color:C.steelLight, marginTop:2 }}>{f.desc}</div>
                  </div>
                  <div style={{ display:"flex", alignItems:"center", gap:4 }}>
                    {f.isLink && (
                      <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke={C.steelLight} strokeWidth="2" strokeLinecap="round" strokeLinejoin="round">
                        <path d="M18 13v6a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V8a2 2 0 0 1 2-2h6"/>
                        <polyline points="15,3 21,3 21,9"/><line x1="10" y1="14" x2="21" y2="3"/>
                      </svg>
                    )}
                    <Icon name="chevronRight" size={18} color={C.steelDim} />
                  </div>
                </button>
              ))}
              {/* Add more forms placeholder */}
              <div style={{ background:"transparent", border:`2px dashed ${C.border}`, borderRadius:14, padding:"16px 18px",
                display:"flex", alignItems:"center", gap:14, opacity:0.6 }}>
                <div style={{ width:44, height:44, borderRadius:12, background:`${C.steelDim}22`, display:"flex", alignItems:"center", justifyContent:"center", flexShrink:0 }}>
                  <Icon name="plus" size={20} color={C.steelLight} />
                </div>
                <div>
                  <div style={{ fontWeight:700, fontSize:13, color:C.steelLight }}>More forms coming soon</div>
                  <div style={{ fontSize:11, color:C.steelDim }}>Additional forms can be added here</div>
                </div>
              </div>
            </div>
          </div>
        )}

        {/* ── ASK A PRO ── */}
        {tab === "askpro" && (
          <div style={{ padding:"20px" }}>
            {/* Header */}
            <div style={{ marginBottom:20 }}>
              <div style={{ display:"flex", alignItems:"center", gap:10, marginBottom:4 }}>
                <div style={{ width:36, height:36, borderRadius:10, background:`${C.red}22`, border:`1px solid ${C.red}44`, display:"flex", alignItems:"center", justifyContent:"center" }}>
                  <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke={C.red} strokeWidth="2" strokeLinecap="round" strokeLinejoin="round">
                    <circle cx="12" cy="12" r="10"/><path d="M9.09 9a3 3 0 0 1 5.83 1c0 2-3 3-3 3"/><line x1="12" y1="17" x2="12.01" y2="17"/>
                  </svg>
                </div>
                <div>
                  <div style={{ fontWeight:900, fontSize:18 }}>Ask a Pro</div>
                  <div style={{ fontSize:12, color:C.steelLight }}>Get answers fast — from training docs or your manager</div>
                </div>
              </div>
            </div>

            {/* Search box */}
            <div style={{ background:C.card, border:`1px solid ${C.border}`, borderRadius:14, padding:16, marginBottom:16 }}>
              <label style={labelStyle}>What do you need help with?</label>
              <textarea
                style={{...inputStyle, minHeight:80, resize:"none", marginBottom:12, fontSize:15}}
                placeholder="e.g. What's the correct flashing method for a chimney on a metal roof?"
                value={proQuestion}
                onChange={e => setProQuestion(e.target.value)}
              />

              {/* Multi-photo upload area */}
              <div style={{ marginBottom:12 }}>
                {/* Photo thumbnails grid */}
                {proPhotos.length > 0 && (
                  <div style={{ display:"grid", gridTemplateColumns:"repeat(3, 1fr)", gap:8, marginBottom:10 }}>
                    {proPhotos.map((p, i) => (
                      <div key={i} style={{ position:"relative", aspectRatio:"1", borderRadius:10, overflow:"hidden", border:`2px solid ${C.red}44` }}>
                        <img src={p.dataUrl} alt={`Photo ${i+1}`} style={{ width:"100%", height:"100%", objectFit:"cover", display:"block" }} />
                        <button onClick={() => removePhoto(i)}
                          style={{ position:"absolute", top:4, right:4, background:"rgba(0,0,0,0.8)", border:"none",
                            borderRadius:"50%", width:22, height:22, display:"flex", alignItems:"center", justifyContent:"center", cursor:"pointer", padding:0 }}>
                          <Icon name="x" size={12} color="#fff" />
                        </button>
                      </div>
                    ))}
                    {/* Add more button */}
                    <label style={{ aspectRatio:"1", borderRadius:10, border:`2px dashed ${C.border}`, display:"flex",
                      flexDirection:"column", alignItems:"center", justifyContent:"center", cursor:"pointer", background:"#111", gap:4 }}>
                      <input type="file" accept="image/*" multiple onChange={handlePhotoSelect} style={{ display:"none" }} />
                      <Icon name="plus" size={20} color={C.steelLight} />
                      <span style={{ fontSize:10, color:C.steelLight, fontWeight:700 }}>Add More</span>
                    </label>
                  </div>
                )}

                {/* Upload button — shown when no photos yet */}
                {proPhotos.length === 0 && (
                  <label style={{ display:"flex", alignItems:"center", gap:12, background:"#111", border:`2px dashed ${C.border}`,
                    borderRadius:10, padding:"14px 16px", marginBottom:0, cursor:"pointer" }}>
                    <input type="file" accept="image/*" multiple onChange={handlePhotoSelect} style={{ display:"none" }} />
                    <div style={{ width:40, height:40, borderRadius:10, background:C.steelDim, display:"flex", alignItems:"center", justifyContent:"center", flexShrink:0 }}>
                      <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke={C.steelLight} strokeWidth="2" strokeLinecap="round" strokeLinejoin="round">
                        <rect x="3" y="3" width="18" height="18" rx="2"/>
                        <circle cx="8.5" cy="8.5" r="1.5"/>
                        <polyline points="21,15 16,10 5,21"/>
                      </svg>
                    </div>
                    <div>
                      <div style={{ fontSize:14, fontWeight:700, color:C.white }}>Attach Photos</div>
                      <div style={{ fontSize:11, color:C.steelLight, marginTop:2 }}>Camera or photo library · Select multiple</div>
                    </div>
                  </label>
                )}

                {proPhotos.length > 0 && (
                  <div style={{ fontSize:11, color:C.steelLight, textAlign:"center" }}>
                    {proPhotos.length} photo{proPhotos.length > 1 ? "s" : ""} attached
                  </div>
                )}
              </div>

              <button onClick={askPro} disabled={proLoading || (!proQuestion.trim() && proPhotos.length === 0)}
                style={{ width:"100%", padding:"13px 0", background: proLoading || (!proQuestion.trim() && proPhotos.length === 0) ? C.steelDim : C.red,
                  border:"none", borderRadius:10, color:"#fff", fontSize:14, fontWeight:800,
                  letterSpacing:"0.06em", textTransform:"uppercase", cursor: proLoading || (!proQuestion.trim() && proPhotos.length === 0) ? "default" : "pointer",
                  display:"flex", alignItems:"center", justifyContent:"center", gap:8 }}>
                {proLoading ? (
                  <>
                    <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="white" strokeWidth="2.5" strokeLinecap="round">
                      <path d="M12 2v4M12 18v4M4.93 4.93l2.83 2.83M16.24 16.24l2.83 2.83M2 12h4M18 12h4M4.93 19.07l2.83-2.83M16.24 7.76l2.83-2.83">
                        <animateTransform attributeName="transform" type="rotate" from="0 12 12" to="360 12 12" dur="0.8s" repeatCount="indefinite"/>
                      </path>
                    </svg>
                    {proPhotos.length > 0 ? "Analyzing photos..." : "Searching..."}
                  </>
                ) : proPhotos.length > 0 && !proQuestion.trim() ? `Analyze ${proPhotos.length} Photo${proPhotos.length > 1 ? "s" : ""}` : "Get Answer"}
              </button>
            </div>

            {/* Answer card */}
            {proAnswer && (
              <div style={{ background:C.card, border:`1px solid ${C.red}44`, borderRadius:14, padding:16, marginBottom:16 }}>
                <div style={{ display:"flex", alignItems:"center", gap:8, marginBottom:12 }}>
                  <div style={{ width:8, height:8, borderRadius:"50%", background:C.red }} />
                  <span style={{ fontSize:11, fontWeight:800, color:C.red, textTransform:"uppercase", letterSpacing:"0.08em" }}>
                    {proAnswer.photoCount > 0 ? `📸 ${proAnswer.photoCount} Photo${proAnswer.photoCount > 1 ? "s" : ""} Analyzed` : proAnswer.source === "training+web" ? "Training Library + Web" : proAnswer.source === "error" ? "Offline" : "Web Search Result"}
                  </span>
                </div>
                <div style={{ fontSize:14, lineHeight:1.7, color:C.white, whiteSpace:"pre-wrap" }}>{proAnswer.text}</div>
                {GDRIVE_LINK && (
                  <a href={GDRIVE_LINK} target="_blank" rel="noreferrer"
                    style={{ display:"inline-flex", alignItems:"center", gap:6, marginTop:12, fontSize:12, color:C.steelLight,
                      background:"#111", border:`1px solid ${C.border}`, borderRadius:8, padding:"7px 12px", textDecoration:"none" }}>
                    <svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke={C.steelLight} strokeWidth="2" strokeLinecap="round"><path d="M18 13v6a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V8a2 2 0 0 1 2-2h6"/><polyline points="15,3 21,3 21,9"/><line x1="10" y1="14" x2="21" y2="3"/></svg>
                    Open Training Library
                  </a>
                )}
              </div>
            )}

            {/* Manager queue */}
            <div style={{ marginBottom:10, display:"flex", justifyContent:"space-between", alignItems:"center" }}>
              <span style={{ fontWeight:800, fontSize:14 }}>Questions to Manager</span>
              <span style={{ fontSize:11, color:C.steelLight, background:C.card, border:`1px solid ${C.border}`, borderRadius:20, padding:"3px 10px" }}>
                {proQueue.filter(q=>q.status==="pending").length} pending
              </span>
            </div>
            <div style={{ display:"flex", flexDirection:"column", gap:10 }}>
              {proQueue.map(q => (
                <div key={q.id} style={{ background:C.card, border:`1px solid ${q.status==="answered" ? "#22C55E44" : C.border}`, borderRadius:14, padding:14 }}>
                  <div style={{ display:"flex", alignItems:"center", justifyContent:"space-between", marginBottom:6 }}>
                    <div style={{ display:"flex", alignItems:"center", gap:6 }}>
                      <div style={{ width:24, height:24, borderRadius:6, background: q.author==="You" ? `${C.red}33` : C.steelDim, display:"flex", alignItems:"center", justifyContent:"center", fontSize:10, fontWeight:900, color: q.author==="You" ? C.red : C.white }}>
                        {q.author[0]}
                      </div>
                      <span style={{ fontSize:12, fontWeight:700, color:C.steelLight }}>{q.author}</span>
                    </div>
                    <div style={{ display:"flex", alignItems:"center", gap:6 }}>
                      <span style={{ fontSize:10, color:C.steelLight }}>{q.time}</span>
                      <div style={{ fontSize:10, fontWeight:800, padding:"2px 8px", borderRadius:20,
                        background: q.status==="answered" ? "#22C55E22" : `${C.warning}22`,
                        color: q.status==="answered" ? C.success : C.warning,
                        border:`1px solid ${q.status==="answered" ? "#22C55E44" : `${C.warning}44`}` }}>
                        {q.status==="answered" ? "✓ Answered" : "Pending"}
                      </div>
                    </div>
                  </div>
                  <div style={{ fontSize:13, color:C.white, marginBottom: (q.answer || (q.photos && q.photos.length > 0)) ? 10 : 0, lineHeight:1.5 }}>"{q.question}"</div>
                  {q.photos && q.photos.length > 0 && (
                    <div style={{ display:"grid", gridTemplateColumns:`repeat(${Math.min(q.photos.length, 3)}, 1fr)`, gap:6, marginBottom: q.answer ? 10 : 0 }}>
                      {q.photos.map((src, pi) => (
                        <img key={pi} src={src} alt={`Photo ${pi+1}`}
                          style={{ width:"100%", aspectRatio:"1", objectFit:"cover", borderRadius:8, border:`1px solid ${C.border}`, display:"block" }} />
                      ))}
                    </div>
                  )}
                  {q.answer && (
                    <div style={{ background:"#111", borderRadius:8, padding:"10px 12px", borderLeft:`3px solid ${C.red}` }}>
                      <div style={{ fontSize:11, fontWeight:800, color:C.red, marginBottom:4, textTransform:"uppercase", letterSpacing:"0.06em" }}>Manager Response</div>
                      <div style={{ fontSize:13, color:C.steelLight, lineHeight:1.5 }}>{q.answer}</div>
                    </div>
                  )}
                </div>
              ))}
            </div>
          </div>
        )}

        {/* ── MESSAGES ── */}
        {tab === "messages" && (
          <div style={{ display:"flex", flexDirection:"column", height:"calc(100vh - 145px)" }}>

            {/* ── If a channel is open ── */}
            {activeChannel ? (() => {
              const isAnnouncement = activeChannel.type === "announcement";
              const isGroup = activeChannel.type === "group";
              const msgs = isAnnouncement ? announcements
                : isGroup ? groups.find(g=>g.id===activeChannel.id)?.messages || []
                : dms.find(d=>d.id===activeChannel.id)?.messages || [];

              return (
                <>
                  {/* Channel header */}
                  <div style={{ padding:"12px 16px", borderBottom:`1px solid ${C.border}`, display:"flex", alignItems:"center", gap:10, background:C.charcoal }}>
                    <button onClick={() => setActiveChannel(null)} style={{ background:"none", border:"none", cursor:"pointer", padding:4, display:"flex" }}>
                      <Icon name="chevronLeft" size={20} color={C.steelLight} />
                    </button>
                    <div style={{ width:34, height:34, borderRadius:10, fontSize:16, display:"flex", alignItems:"center", justifyContent:"center",
                      background: isAnnouncement ? `${C.red}22` : C.steelDim }}>
                      {isAnnouncement ? "📢" : activeChannel.avatar}
                    </div>
                    <div style={{ flex:1 }}>
                      <div style={{ fontSize:14, fontWeight:800, color:C.white }}>{activeChannel.name}</div>
                      <div style={{ fontSize:10, color:C.steelLight }}>
                        {isAnnouncement ? "Company-wide announcements" : isGroup ? `Group · ${groups.find(g=>g.id===activeChannel.id)?.members.length} members` : "Direct message"}
                      </div>
                    </div>
                    {isAnnouncement && <div style={{ fontSize:9, fontWeight:800, background:C.red, color:"#fff", borderRadius:4, padding:"2px 7px", textTransform:"uppercase" }}>MANAGER</div>}
                  </div>

                  {/* Messages */}
                  <div style={{ flex:1, overflowY:"auto", padding:"16px 16px 8px", display:"flex", flexDirection:"column", gap:10 }}>
                    {msgs.length === 0 && (
                      <div style={{ textAlign:"center", color:C.steelLight, fontSize:13, marginTop:40 }}>No messages yet. Start the conversation!</div>
                    )}
                    {msgs.map((m,i) => {
                      const isMe = m.author === "You";
                      return (
                        <div key={m.id} style={{ display:"flex", gap:10, alignItems:"flex-start", flexDirection: isMe ? "row-reverse" : "row" }}>
                          {!isMe && (
                            <div style={{ width:32, height:32, borderRadius:9, background: m.author==="Cory" ? C.red : C.steelDim,
                              display:"flex", alignItems:"center", justifyContent:"center", fontWeight:900, fontSize:11, color:"#fff", flexShrink:0 }}>
                              {m.avatar}
                            </div>
                          )}
                          <div style={{ maxWidth:"75%" }}>
                            {!isMe && <div style={{ fontSize:11, fontWeight:800, color: m.author==="Cory" ? C.red : C.steelLight, marginBottom:3 }}>{m.author}</div>}
                            <div style={{ background: isMe ? C.red : C.card, border:`1px solid ${isMe ? C.red : C.border}`,
                              borderRadius: isMe ? "12px 4px 12px 12px" : "4px 12px 12px 12px",
                              padding:"10px 13px", fontSize:14, lineHeight:1.5, color:"#fff" }}>
                              {m.text}
                            </div>
                            <div style={{ fontSize:10, color:C.steelLight, marginTop:3, textAlign: isMe ? "right" : "left" }}>{m.time}</div>
                          </div>
                        </div>
                      );
                    })}
                  </div>

                  {/* Input — managers only for announcements */}
                  {(!isAnnouncement || isManager) ? (
                    <div style={{ padding:"10px 14px", borderTop:`1px solid ${C.border}`, display:"flex", gap:8, background:C.charcoal }}>
                      <input style={{...inputStyle, flex:1, padding:"10px 14px"}}
                        placeholder={isAnnouncement ? "Post an announcement..." : "Type a message..."}
                        value={newMsg} onChange={e=>setNewMsg(e.target.value)}
                        onKeyDown={e=>e.key==="Enter" && sendChannelMessage()} />
                      <button onClick={sendChannelMessage} style={{ background:C.red, border:"none", borderRadius:10, padding:"10px 14px", cursor:"pointer", display:"flex", alignItems:"center" }}>
                        <Icon name="send" size={18} color="#fff" />
                      </button>
                    </div>
                  ) : (
                    <div style={{ padding:"12px 16px", borderTop:`1px solid ${C.border}`, background:C.charcoal, textAlign:"center", fontSize:12, color:C.steelLight }}>
                      Only managers can post announcements
                    </div>
                  )}
                </>
              );
            })() : (
              <>
                {/* ── Channel list view ── */}

                {/* Three-tab switcher */}
                <div style={{ display:"grid", gridTemplateColumns:"1fr 1fr 1fr", borderBottom:`1px solid ${C.border}`, background:C.charcoal }}>
                  {[
                    { id:"announcements", emoji:"📢", label:"Announce" },
                    { id:"groups", emoji:"👥", label:"Groups" },
                    { id:"dms", emoji:"💬", label:"Direct" },
                  ].map(t => (
                    <button key={t.id} onClick={() => setMsgTab(t.id)}
                      style={{ padding:"12px 4px", background:"transparent", border:"none",
                        borderBottom: msgTab===t.id ? `2px solid ${C.red}` : "2px solid transparent",
                        cursor:"pointer", display:"flex", flexDirection:"column", alignItems:"center", gap:3 }}>
                      <span style={{ fontSize:18 }}>{t.emoji}</span>
                      <span style={{ fontSize:10, fontWeight:800, color: msgTab===t.id ? C.red : C.steelLight,
                        textTransform:"uppercase", letterSpacing:"0.05em" }}>{t.label}</span>
                    </button>
                  ))}
                </div>

                <div style={{ flex:1, overflowY:"auto" }}>

                  {/* ANNOUNCEMENTS tab */}
                  {msgTab === "announcements" && (
                    <div>
                      <button onClick={() => setActiveChannel({ type:"announcement", name:"Company Announcements", avatar:"📢" })}
                        style={{ width:"100%", background:`${C.red}12`, border:"none", borderBottom:`1px solid ${C.border}`,
                          padding:"16px 20px", cursor:"pointer", textAlign:"left", display:"flex", alignItems:"center", gap:12 }}>
                        <div style={{ width:44, height:44, borderRadius:12, background:`${C.red}22`, border:`1px solid ${C.red}44`,
                          display:"flex", alignItems:"center", justifyContent:"center", fontSize:20, flexShrink:0 }}>📢</div>
                        <div style={{ flex:1 }}>
                          <div style={{ fontSize:14, fontWeight:800, color:C.white }}>Company Announcements</div>
                          <div style={{ fontSize:12, color:C.steelLight, marginTop:2 }}>{announcements[announcements.length-1]?.text.slice(0,45)}...</div>
                        </div>
                        <div style={{ display:"flex", flexDirection:"column", alignItems:"flex-end", gap:4 }}>
                          <div style={{ fontSize:9, fontWeight:800, background:C.red, color:"#fff", borderRadius:4, padding:"2px 6px", textTransform:"uppercase" }}>MANAGER</div>
                          <span style={{ fontSize:10, color:C.steelLight }}>{announcements.length} posts</span>
                        </div>
                      </button>
                      <div style={{ padding:"20px", textAlign:"center", color:C.steelLight, fontSize:12, lineHeight:1.6 }}>
                        📌 Announcements are posted by managers and visible to the entire crew.
                      </div>
                    </div>
                  )}

                  {/* GROUPS tab */}
                  {msgTab === "groups" && (
                    <div>
                      {isManager && (
                        <div style={{ padding:"12px 16px", borderBottom:`1px solid ${C.border}` }}>
                          {showNewGroup ? (
                            <div style={{ display:"flex", gap:8 }}>
                              <input style={{...inputStyle, flex:1}} placeholder="Group name..." value={newGroupName}
                                onChange={e=>setNewGroupName(e.target.value)} onKeyDown={e=>e.key==="Enter"&&createGroup()} autoFocus />
                              <button onClick={createGroup} style={{ background:C.red, border:"none", borderRadius:8, padding:"8px 14px", cursor:"pointer", color:"#fff", fontWeight:800, fontSize:12 }}>Create</button>
                              <button onClick={()=>setShowNewGroup(false)} style={{ background:C.steelDim, border:"none", borderRadius:8, padding:"8px 12px", cursor:"pointer" }}>
                                <Icon name="x" size={14} color="#fff" />
                              </button>
                            </div>
                          ) : (
                            <button onClick={()=>setShowNewGroup(true)}
                              style={{ width:"100%", background:`${C.red}18`, border:`1px dashed ${C.red}44`, borderRadius:10,
                                padding:"10px", cursor:"pointer", color:C.red, fontWeight:800, fontSize:13,
                                display:"flex", alignItems:"center", justifyContent:"center", gap:6 }}>
                              <Icon name="plus" size={16} color={C.red} /> New Group
                            </button>
                          )}
                        </div>
                      )}
                      {groups.map(g => (
                        <button key={g.id} onClick={() => setActiveChannel({ type:"group", id:g.id, name:g.name, avatar:g.avatar })}
                          style={{ width:"100%", background:"transparent", border:"none", borderBottom:`1px solid ${C.border}`,
                            padding:"14px 20px", cursor:"pointer", textAlign:"left", display:"flex", alignItems:"center", gap:12 }}>
                          <div style={{ width:44, height:44, borderRadius:12, background:C.card, border:`1px solid ${C.border}`,
                            display:"flex", alignItems:"center", justifyContent:"center", fontSize:20, flexShrink:0 }}>{g.avatar}</div>
                          <div style={{ flex:1, minWidth:0 }}>
                            <div style={{ fontSize:14, fontWeight:800, color:C.white }}>{g.name}</div>
                            <div style={{ fontSize:12, color:C.steelLight, marginTop:2, whiteSpace:"nowrap", overflow:"hidden", textOverflow:"ellipsis" }}>
                              {g.messages.length > 0 ? g.messages[g.messages.length-1].text.slice(0,40)+"..." : "No messages yet"}
                            </div>
                          </div>
                          <div style={{ display:"flex", flexDirection:"column", alignItems:"flex-end", gap:4, flexShrink:0 }}>
                            <span style={{ fontSize:10, color:C.steelLight }}>{g.members.length} members</span>
                            <Icon name="chevronRight" size={14} color={C.steelDim} />
                          </div>
                        </button>
                      ))}
                    </div>
                  )}

                  {/* DIRECT MESSAGES tab */}
                  {msgTab === "dms" && (
                    <div>
                      {dms.map(d => {
                        const lastMsg = d.messages[d.messages.length-1];
                        const unread = d.messages.filter(m=>m.author!=="You").length > 0;
                        return (
                          <button key={d.id} onClick={() => setActiveChannel({ type:"dm", id:d.id, name:d.name, avatar:d.avatar })}
                            style={{ width:"100%", background:"transparent", border:"none", borderBottom:`1px solid ${C.border}`,
                              padding:"14px 20px", cursor:"pointer", textAlign:"left", display:"flex", alignItems:"center", gap:12 }}>
                            <div style={{ position:"relative", flexShrink:0 }}>
                              <div style={{ width:44, height:44, borderRadius:"50%", background: C.steelDim,
                                display:"flex", alignItems:"center", justifyContent:"center", fontWeight:900, fontSize:14, color:"#fff" }}>
                                {d.avatar[0]}
                              </div>
                              {unread && lastMsg && lastMsg.author !== "You" && (
                                <div style={{ position:"absolute", top:0, right:0, width:10, height:10, background:C.red, borderRadius:"50%", border:`2px solid ${C.black}` }} />
                              )}
                            </div>
                            <div style={{ flex:1, minWidth:0 }}>
                              <div style={{ fontSize:14, fontWeight:800, color:C.white }}>{d.name}</div>
                              <div style={{ fontSize:12, color:C.steelLight, marginTop:2, whiteSpace:"nowrap", overflow:"hidden", textOverflow:"ellipsis" }}>
                                {lastMsg ? (lastMsg.author==="You" ? "You: " : "") + lastMsg.text.slice(0,38)+"..." : "Start a conversation"}
                              </div>
                            </div>
                            <div style={{ flexShrink:0 }}>
                              <span style={{ fontSize:10, color:C.steelLight }}>{lastMsg?.time || ""}</span>
                            </div>
                          </button>
                        );
                      })}
                    </div>
                  )}

                </div>
              </>
            )}
          </div>
        )}
      </div>

      {/* Bottom Nav */}
      <div style={{ position:"fixed", bottom:0, left:"50%", transform:"translateX(-50%)", width:"100%", maxWidth:480,
        background:C.charcoal, borderTop:`1px solid ${C.border}`, display:"flex", padding:"8px 0 12px", zIndex:20 }}>
        {[
          { id:"dashboard", icon:"dashboard", label:"Dashboard" },
          { id:"forms", icon:"forms", label:"Forms" },
          { id:"askpro", icon:"askpro", label:"Ask a Pro" },
          { id:"messages", icon:"messages", label:"Messages" },
        ].map(t => (
          <button key={t.id} onClick={() => setTab(t.id)}
            style={{ flex:1, background:"none", border:"none", cursor:"pointer", display:"flex", flexDirection:"column", alignItems:"center", gap:4, padding:"6px 0" }}>
            <Icon name={t.icon} size={22} color={tab===t.id ? C.red : C.steelLight} />
            <span style={{ fontSize:10, fontWeight:700, color:tab===t.id ? C.red : C.steelLight, textTransform:"uppercase", letterSpacing:"0.06em" }}>{t.label}</span>
            {tab===t.id && <div style={{ width:20, height:2, background:C.red, borderRadius:2, marginTop:2 }} />}
          </button>
        ))}
      </div>

      {toast && <Toast msg={toast} />}
    </div>
  );
}
