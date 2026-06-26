import React, { useState, useMemo, useEffect } from 'react';

// Color Guide constants used explicitly inside styling
const COLORS = {
  royalBlue: '#0000CC',
  purple: '#660099',
  yellow: '#FFCC00',
  green: '#28A745',
  white: '#FFFFFF',
  gray: '#F8F9FA',
  charcoal: '#212529',
};

// SVG Icon Pack with custom inline colors and sizes
const Icons = {
  Building: ({ className = "w-5 h-5", color = "currentColor" }) => (
    <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" strokeWidth={2} stroke={color} className={className}>
      <path strokeLinecap="round" strokeLinejoin="round" d="M12 21v-8.25M15.75 21v-8.25M8.25 21v-8.25M3 9l9-6 9 6m-1.5 12V10.332A48.36 48.36 0 0 0 12 9.75c-2.551 0-5.053.244-7.5 1.725V21h16.5ZM6 6h.008v.008H6V6Z" />
    </svg>
  ),
  User: ({ className = "w-5 h-5", color = "currentColor" }) => (
    <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" strokeWidth={2} stroke={color} className={className}>
      <path strokeLinecap="round" strokeLinejoin="round" d="M15.75 6a3.75 3.75 0 1 1-7.5 0 3.75 3.75 0 0 1 7.5 0ZM4.501 20.118a7.5 7.5 0 0 1 14.998 0A17.933 17.933 0 0 1 12 21.75c-2.676 0-5.216-.584-7.499-1.632Z" />
    </svg>
  ),
  Wrench: ({ className = "w-5 h-5", color = "currentColor" }) => (
    <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" strokeWidth={2} stroke={color} className={className}>
      <path strokeLinecap="round" strokeLinejoin="round" d="M11.42 15.17 17.25 21A2.652 2.652 0 0 0 21 17.25l-5.83-5.83m0 0a2.902 2.902 0 1 1-4.101-4.101m4.1 4.1L21 21M15.17 11.42 21 5.58A2.652 2.652 0 0 0 17.25 1.83l-5.83 5.83m0 0a2.902 2.902 0 1 0-4.101 4.101M11.42 15.17 5.58 21A2.652 2.652 0 0 1 1.83 17.25l5.83-5.83m0 0A2.902 2.902 0 1 1 11.4 7.3" />
    </svg>
  ),
  Briefcase: ({ className = "w-5 h-5", color = "currentColor" }) => (
    <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" strokeWidth={2} stroke={color} className={className}>
      <path strokeLinecap="round" strokeLinejoin="round" d="M20.25 14.15v4.25c0 .414-.336.75-.75.75H4.5a.75.75 0 0 1-.75-.75v-4.25m16.5 0a3 3 0 0 0-3-3H6.25a3 3 0 0 0-3 3m16.5 0V9a2.25 2.25 0 0 0-2.25-2.25H16.5V4.5A2.25 2.25 0 0 0 14.25 2.25h-4.5A2.25 2.25 0 0 0 7.5 4.5v1.5H6A2.25 2.25 0 0 0 3.75 9v5.15M7.5 6a1.5 1.5 0 0 1 1.5-1.5h4.5A1.5 1.5 0 0 1 15 6v1.5H7.5V6Z" />
    </svg>
  ),
  Check: ({ className = "w-5 h-5", color = "currentColor" }) => (
    <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" strokeWidth={2.5} stroke={color} className={className}>
      <path strokeLinecap="round" strokeLinejoin="round" d="m4.5 12.75 6 6 9-13.5" />
    </svg>
  ),
  ArrowRight: ({ className = "w-4 h-4", color = "currentColor" }) => (
    <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" strokeWidth={2} stroke={color} className={className}>
      <path strokeLinecap="round" strokeLinejoin="round" d="M13.5 4.5 21 12m0 0-7.5 7.5M21 12H3" />
    </svg>
  ),
  Shield: ({ className = "w-6 h-6", color = "currentColor" }) => (
    <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" strokeWidth={2} stroke={color} className={className}>
      <path strokeLinecap="round" strokeLinejoin="round" d="M9 12.75 11.25 15 15 9.75m-3-7.036A11.959 11.959 0 0 1 3.598 6 11.99 11.99 0 0 0 3 9.749c0 5.592 3.824 10.29 9 11.623 5.176-1.332 9-6.03 9-11.622 0-1.31-.21-2.571-.598-3.751h-.152c-3.196 0-6.1-1.248-8.25-3.285Z" />
    </svg>
  ),
  Sparkles: ({ className = "w-5 h-5", color = "currentColor" }) => (
    <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" strokeWidth={2} stroke={color} className={className}>
      <path strokeLinecap="round" strokeLinejoin="round" d="M9.813 15.904 9 21l-.813-5.096L3 15l5.187-.813L9 9l.813 5.187L15 15l-5.187.813ZM18 10.5l-.563 2.438L15 13.5l2.438.563.563 2.438.563-2.438L21 13.5l-2.438-.563L18 10.5ZM18.5 3l-.375 1.625L16.5 5l1.625.375.375 1.625.375-1.625L21.5 5l-1.625-.375L18.5 3Z" />
    </svg>
  )
};

export default function App() {
  const [activeTab, setActiveTab] = useState('home'); // home, ecosystem, simulator, calculator, compliance, api-docs
  const [activeRole, setActiveRole] = useState('client'); // client, b2b, skilled, laborer
  const [toast, setToast] = useState(null);

  // Simulated Database State loaded with Philippine data
  const [projects, setProjects] = useState([
    {
      id: "PRJ-903",
      title: "Commercial Condominium Lobby Renovation",
      clientName: "Ayala-Land Partners Inc.",
      type: "B2B", // Large Project (>= 500,000 PHP)
      location: "Makati City, Metro Manila",
      budget: 3500000,
      description: "Overhaul of the ground-floor reception area. Requires structural interior drywalls, safety glazing, and premium tile installations. All permits must be BIR/Mayor cleared.",
      status: "In Escrow",
      leadFeePaid: true,
      bidsCount: 4,
      date: "2026-05-18",
      milestones: [
        { label: "Site Clearing & Demolition", complete: true },
        { label: "Framing & Rough Electricals", complete: false },
        { label: "Surface Finishing & Inspection", complete: false }
      ]
    },
    {
      id: "PRJ-411",
      title: "Sub-division Residential Fence Construction",
      clientName: "Architect Katrina Gopez",
      type: "B2B",
      location: "Quezon City, Metro Manila",
      budget: 850000,
      description: "Construction of a 30-meter reinforced concrete hollow block (CHB) perimeter fence with integrated main iron gate.",
      status: "Matching",
      leadFeePaid: false,
      bidsCount: 1,
      date: "2026-05-19",
      milestones: [
        { label: "Foundation Excavation", complete: false },
        { label: "Block Laying & Plastering", complete: false }
      ]
    },
    {
      id: "PRJ-108",
      title: "Split-Type Inverter AC Maintenance & Piping Installation",
      clientName: "Dr. Ronald Reyes",
      type: "Skilled", // Mini-job (< 500,000 PHP)
      location: "BGC, Taguig",
      budget: 8500,
      description: "Standard copper line piping setup (15ft) and wall mount bracket alignment for a 2.0 HP Panasonic unit.",
      status: "In Progress",
      assignedTo: "Marvin Cruz (HVAC Specialist)",
      date: "2026-05-20",
      milestones: [
        { label: "Copper Line Run & Leak Test", complete: true },
        { label: "Indoor/Outdoor Mounting", complete: false }
      ]
    },
    {
      id: "PRJ-221",
      title: "Living Room Dual-Tone Accent Painting",
      clientName: "Sophia Hernandez",
      type: "Skilled",
      location: "San Pedro, Calabarzon",
      budget: 4500,
      description: "Applying premium anti-bacterial latex paint on 2 large walls. Sanding and minor putty works required.",
      status: "Completed",
      assignedTo: "Danilo Abad",
      date: "2026-05-15",
      milestones: [
        { label: "Wall Prep & Priming", complete: true },
        { label: "Double Coat Application", complete: true }
      ]
    }
  ]);

  const [laborers, setLaborers] = useState([
    { id: "LAB-110", name: "Ramon Valenzuela", specialty: "Masonry & Plastering", rating: 4.8, status: "Available", rate: "₱850/day", reviews: 14, location: "Pasig City" },
    { id: "LAB-112", name: "Danilo Cruz", specialty: "General Carpenter & Helper", rating: 4.6, status: "Available", rate: "₱750/day", reviews: 9, location: "Caloocan" },
    { id: "LAB-115", name: "Esteban Reyes", specialty: "Assistant Electrician / Wireman", rating: 4.9, status: "Hired", rate: "₱900/day", reviews: 22, location: "Muntinlupa" },
    { id: "LAB-118", name: "Ruel Panganiban", specialty: "Steel Welder & Metal Grader", rating: 4.7, status: "Available", rate: "₱950/day", reviews: 18, location: "Taguig" }
  ]);

  // Pricing / Variable State for live business model simulation
  const [simulationVolume, setSimulationVolume] = useState(15); 
  const [simulatedB2BVal, setSimulatedB2BVal] = useState(2500000); 
  const [simulatedSkilledVal, setSimulatedSkilledVal] = useState(7500); 
  const [staffingReferralFee, setStaffingReferralFee] = useState(1200); 

  // Form states for adding a new project
  const [newTitle, setNewTitle] = useState('');
  const [newClient, setNewClient] = useState('');
  const [newDesc, setNewDesc] = useState('');
  const [newLoc, setNewLoc] = useState('Metro Manila');
  const [newBudget, setNewBudget] = useState('');

  const showToast = (message, type = 'success') => {
    setToast({ message, type });
  };

  useEffect(() => {
    if (toast) {
      const timer = setTimeout(() => setToast(null), 3500);
      return () => clearTimeout(timer);
    }
  }, [toast]);

  // Business Model Financial Calculators
  const calculateB2BCommission = (budget) => {
    let rate = 0.10;
    if (budget >= 5000000) {
      rate = 0.06; 
    } else if (budget >= 1000000) {
      rate = 0.08;
    }
    const commission = budget * rate;
    const leadFee = budget >= 2000000 ? 1500 : (budget >= 1000000 ? 1000 : 500);
    return { rate: rate * 100, commission, leadFee, contractorNet: budget - commission - leadFee };
  };

  const calculateSkilledCommission = (budget) => {
    const rate = 0.18; 
    const commission = budget * rate;
    const workerEarnings = budget - commission;
    return { rate: rate * 100, commission, workerEarnings };
  };

  // Add new matched project inquiry
  const handleCreateProject = (e) => {
    e.preventDefault();
    if (!newTitle || !newBudget || !newClient || !newDesc) {
      showToast("Please fully fill out all project query fields.", "error");
      return;
    }

    const budgetVal = parseFloat(newBudget);
    if (isNaN(budgetVal) || budgetVal <= 0) {
      showToast("Please input a valid positive budget value.", "error");
      return;
    }

    const isB2B = budgetVal >= 500000;

    const newPrj = {
      id: `PRJ-${Math.floor(100 + Math.random() * 899)}`,
      title: newTitle,
      clientName: newClient,
      type: isB2B ? "B2B" : "Skilled",
      location: newLoc,
      budget: budgetVal,
      description: newDesc,
      status: "Matching",
      leadFeePaid: false,
      bidsCount: 0,
      date: new Date().toISOString().split('T')[0],
      milestones: isB2B 
        ? [
            { label: "Permits & Structural Framework Approval", complete: false },
            { label: "Core Roughing-ins & Utilities", complete: false },
            { label: "Final Turn-over & Client Punching List", complete: false }
          ]
        : [
            { label: "Initial Preparatory setup & Dry run", complete: false },
            { label: "Final Surface finish or fixture test", complete: false }
          ]
    };

    setProjects([newPrj, ...projects]);
    setNewTitle('');
    setNewClient('');
    setNewDesc('');
    setNewBudget('');
    
    showToast(`Project registered! Auto-routed to ${isB2B ? "B2B Contractors" : "Skilled Individuals"} based on ₱500,000 spec boundary.`, "success");
  };

  const handlePayLead = (id) => {
    setProjects(projects.map(p => p.id === id ? { ...p, leadFeePaid: true, status: "Matched" } : p));
    showToast("Upfront Lead Fee paid. Contractor connection confirmed!", "success");
  };

  const handleToggleMilestone = (projId, milestoneIdx) => {
    setProjects(projects.map(p => {
      if (p.id === projId) {
        const nextMilestones = [...p.milestones];
        nextMilestones[milestoneIdx].complete = !nextMilestones[milestoneIdx].complete;
        const allCompleted = nextMilestones.every(m => m.complete);
        return {
          ...p,
          milestones: nextMilestones,
          status: allCompleted ? "Completed" : "In Progress"
        };
      }
      return p;
    }));
    showToast("Milestone updated. State saved to escrow ledger.", "success");
  };

  const handleHireLaborerFromRegistry = (laborerId) => {
    setLaborers(laborers.map(l => l.id === laborerId ? { ...l, status: "Hired" } : l));
    showToast(`Laborer matched! Referral fee of ₱${staffingReferralFee.toLocaleString()} added to contractor billing.`, "success");
  };

  return (
    <div className="min-h-screen bg-white text-[#212529] flex flex-col font-sans antialiased selection:bg-[#0000CC] selection:text-white">
      
      {/* Toast Alert Drawer */}
      {toast && (
        <div className="fixed bottom-6 right-6 z-50 p-4 rounded-xl shadow-xl flex items-center gap-3 border border-[#0000CC]/20 bg-white text-[#212529] animate-slideUp max-w-sm">
          <div className="p-1.5 rounded-full bg-[#FFCC00]/10 text-[#0000CC]">
            <Icons.Check className="w-5 h-5" color={COLORS.royalBlue} />
          </div>
          <div>
            <p className="text-xs font-bold">{toast.message}</p>
          </div>
        </div>
      )}

      {/* Top Menu Bar: Deep Royal Blue background with high contrast white layout */}
      <header className="sticky top-0 z-40 bg-[#0000CC] text-white shadow-lg">
        <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
          
          {/* Reconstructed Brand Logo */}
          <div className="flex items-center gap-3 cursor-pointer" onClick={() => setActiveTab('home')}>
            <div className="w-10 h-10 flex items-center justify-center bg-white rounded-lg p-1 shadow-md">
              <svg viewBox="0 0 500 500" className="w-full h-full">
                <path d="M 235,30 L 70,125 L 70,375 L 235,470 L 235,370 L 140,315 L 140,270 L 210,230 L 140,190 L 140,145 L 235,90 Z" fill={COLORS.purple} />
                <path d="M 265,30 L 430,125 L 430,375 L 265,470 L 265,90 L 360,145 L 360,315 L 265,370 Z" fill={COLORS.royalBlue} />
                <circle cx="250" cy="270" r="45" fill={COLORS.white} />
                <path d="M 160,250 L 250,150 L 340,250 L 320,265 L 250,185 L 180,265 Z" fill={COLORS.charcoal} stroke={COLORS.white} strokeWidth="8" />
              </svg>
            </div>
            <div>
              <span className="text-xl font-black tracking-tight text-white block">
                BilDest
              </span>
              <span className="block text-[8px] text-[#FFCC00] uppercase tracking-widest font-black">
                CONSOLIDATED BUILDERS
              </span>
            </div>
          </div>

          {/* Navigation Links */}
          <nav className="hidden lg:flex items-center gap-1">
            {[
              { id: 'home', label: 'Platform Overview' },
              { id: 'ecosystem', label: 'Ecosystem Portals' },
              { id: 'simulator', label: 'Inquiry Dispatcher' },
              { id: 'calculator', label: 'Monetization & Calculator' },
              { id: 'compliance', label: 'PH Vetting Laws' },
              { id: 'api-docs', label: 'Tech Specifications' }
            ].map(tab => (
              <button
                key={tab.id}
                onClick={() => setActiveTab(tab.id)}
                className={`px-3 py-2 rounded-lg text-xs font-bold uppercase tracking-wider transition-all duration-150 ${
                  activeTab === tab.id 
                    ? 'bg-white text-[#0000CC] shadow-inner' 
                    : 'text-white/80 hover:text-white hover:bg-[#660099]'
                }`}
              >
                {tab.label}
              </button>
            ))}
          </nav>

          {/* High visibility CTA: Vibrant Yellow Button */}
          <button 
            onClick={() => { setActiveTab('simulator'); showToast("Switched to active service booking sandbox.", "info"); }}
            style={{ backgroundColor: COLORS.yellow, color: COLORS.charcoal }}
            className="inline-flex items-center gap-2 text-xs font-black uppercase tracking-wider px-4.5 py-3 rounded-xl shadow-md transition-all hover:opacity-90 transform active:scale-95"
          >
            <span>Book a Service</span>
            <Icons.ArrowRight color={COLORS.charcoal} />
          </button>
        </div>
      </header>

      {/* Main Body */}
      <main className="flex-grow max-w-7xl w-full mx-auto px-4 sm:px-6 lg:px-8 py-10">
        
        {/* TAB 1: MARKET OVERVIEW */}
        {activeTab === 'home' && (
          <div className="space-y-16 animate-fadeIn">
            
            {/* Elegant Hero Pitch */}
            <div className="text-center max-w-4xl mx-auto space-y-6 py-4">
              <span className="inline-flex items-center gap-1.5 px-3 py-1 rounded-full text-xs font-bold bg-[#660099]/10 text-[#660099] border border-[#660099]/20">
                <Icons.Sparkles className="w-4 h-4" color={COLORS.purple} /> Verified Local Builders Ecosystem
              </span>
              
              <h1 className="text-4xl sm:text-6xl font-black tracking-tight leading-none text-[#212529]">
                Connecting Philippine Construction <br />
                <span className="text-transparent bg-clip-text bg-gradient-to-r from-[#0000CC] to-[#660099]">
                  with Trust and Certainty
                </span>
              </h1>
              
              <p className="text-sm sm:text-base text-slate-600 max-w-2xl mx-auto leading-relaxed">
                Empowering property owners with vetted B2B General Contractors for massive building works, and independent skilled specialists for quick home service repairs. Secure milestone protection guaranteed.
              </p>

              <div className="flex flex-wrap justify-center gap-4 pt-4">
                <button 
                  onClick={() => setActiveTab('simulator')}
                  style={{ backgroundColor: COLORS.yellow, color: COLORS.charcoal }}
                  className="font-black px-6 py-3.5 rounded-xl transition-all shadow-md text-xs tracking-wider uppercase hover:opacity-95"
                >
                  Submit Project Inquiry
                </button>
                <button 
                  onClick={() => setActiveTab('calculator')}
                  className="bg-[#F8F9FA] hover:bg-slate-200 text-[#0000CC] font-bold px-6 py-3.5 rounded-xl border border-slate-300 transition-all text-xs tracking-wider uppercase"
                >
                  Explore Financial Model
                </button>
              </div>
            </div>

            {/* Quick Metrics (Light theme, soft gray backgrounds) */}
            <div className="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6">
              
              <div className="bg-[#F8F9FA] p-6 rounded-2xl border border-slate-250">
                <div className="flex justify-between items-start mb-4">
                  <span className="text-xs font-black text-[#0000CC] uppercase tracking-wider">1. B2B Contractors</span>
                  <span className="p-1.5 rounded-lg bg-[#0000CC]/10 text-[#0000CC]"><Icons.Building className="w-4 h-4" color={COLORS.royalBlue} /></span>
                </div>
                <h3 className="text-2xl font-black text-[#212529]">5% – 10%</h3>
                <p className="text-xs text-slate-500 mt-1">Platform commissions with low-fee lead validation models for verified builders.</p>
              </div>

              <div className="bg-[#F8F9FA] p-6 rounded-2xl border border-slate-250">
                <div className="flex justify-between items-start mb-4">
                  <span className="text-xs font-black text-[#660099] uppercase tracking-wider">2. Skilled Trades</span>
                  <span className="p-1.5 rounded-lg bg-[#660099]/10 text-[#660099]"><Icons.Wrench className="w-4 h-4" color={COLORS.purple} /></span>
                </div>
                <h3 className="text-2xl font-black text-[#212529]">15% – 20%</h3>
                <p className="text-xs text-slate-500 mt-1">Commissions for high frequency household repair matched leads.</p>
              </div>

              <div className="bg-[#F8F9FA] p-6 rounded-2xl border border-slate-250">
                <div className="flex justify-between items-start mb-4">
                  <span className="text-xs font-black text-[#28A745] uppercase tracking-wider">3. Client Search</span>
                  <span className="p-1.5 rounded-lg bg-[#28A745]/10 text-[#28A745]"><Icons.User className="w-4 h-4" color={COLORS.green} /></span>
                </div>
                <h3 className="text-2xl font-black text-[#212529]">₱0.00</h3>
                <p className="text-xs text-slate-500 mt-1">100% Free registration and lead publishing for residential property clients.</p>
              </div>

              <div className="bg-[#F8F9FA] p-6 rounded-2xl border border-slate-250">
                <div className="flex justify-between items-start mb-4">
                  <span className="text-xs font-black text-[#660099] uppercase tracking-wider">4. Worker Match</span>
                  <span className="p-1.5 rounded-lg bg-[#FFCC00]/15 text-[#660099]"><Icons.Briefcase className="w-4 h-4" color={COLORS.purple} /></span>
                </div>
                <h3 className="text-2xl font-black text-[#212529]">₱500 – 1.5K</h3>
                <p className="text-xs text-slate-500 mt-1">One-time referral rewards for direct labor staffing fulfillment checks.</p>
              </div>

            </div>

            {/* Strategic Value Proposition (High contrast light mode layout) */}
            <div className="bg-[#F8F9FA] border border-slate-200 p-8 sm:p-12 rounded-3xl space-y-8">
              <div className="max-w-2xl">
                <h2 className="text-2xl sm:text-3xl font-extrabold text-[#212529]">The BilDest Ecosystem Flow</h2>
                <p className="text-slate-600 text-xs sm:text-sm mt-2">
                  Resolving the structural imbalances of home remodeling and civil development by creating clear workflows.
                </p>
              </div>

              <div className="grid grid-cols-1 md:grid-cols-3 gap-8">
                
                <div className="space-y-3 bg-white p-6 rounded-xl border border-slate-200 shadow-sm">
                  <div className="w-10 h-10 rounded-xl bg-[#0000CC]/10 text-[#0000CC] flex items-center justify-center font-black">1</div>
                  <h4 className="text-sm font-bold text-[#212529]">Classification Threshold</h4>
                  <p className="text-xs text-slate-500 leading-relaxed">
                    Auto-routes assignments according to scale. Large projects ( $\ge$ ₱500k) link directly to B2B companies, while minor operations link to solo carpenters or plumbers.
                  </p>
                </div>

                <div className="space-y-3 bg-white p-6 rounded-xl border border-slate-200 shadow-sm">
                  <div className="w-10 h-10 rounded-xl bg-[#660099]/10 text-[#660099] flex items-center justify-center font-black">2</div>
                  <h4 className="text-sm font-bold text-[#212529]">Milestone Escrows</h4>
                  <p className="text-xs text-slate-500 leading-relaxed">
                    Client funds are deposited safely inside our secure lockboxes, triggered automatically to providers upon verification of photographic evidence.
                  </p>
                </div>

                <div className="space-y-3 bg-white p-6 rounded-xl border border-slate-200 shadow-sm">
                  <div className="w-10 h-10 rounded-xl bg-[#28A745]/10 text-[#28A745] flex items-center justify-center font-black">3</div>
                  <h4 className="text-sm font-bold text-[#212529]">Direct Crew Scaling</h4>
                  <p className="text-xs text-slate-500 leading-relaxed">
                    General contractors can supplement active workforce teams with verified helpers through our staffing module on an as-needed basis.
                  </p>
                </div>

              </div>
            </div>

          </div>
        )}

        {/* TAB 2: ECOSYSTEM PORTALS */}
        {activeTab === 'ecosystem' && (
          <div className="space-y-10 animate-fadeIn">
            
            {/* Tab Header with premium selectors */}
            <div className="flex flex-col md:flex-row items-start md:items-center justify-between gap-6 pb-6 border-b border-slate-200">
              <div>
                <h2 className="text-3xl font-extrabold text-[#212529]">Ecosystem Actors Dashboards</h2>
                <p className="text-slate-600 text-xs sm:text-sm">Switch roles to evaluate distinct workflows designed for each market side.</p>
              </div>
              
              {/* Role Selectors: Deep blue background tabs with yellow highlighting */}
              <div className="flex flex-wrap gap-2 bg-[#F8F9FA] p-1.5 rounded-2xl border border-slate-200">
                {[
                  { id: 'client', label: '1. Homeowner/Client', color: 'border-[#0000CC] text-[#0000CC] bg-[#0000CC]/10' },
                  { id: 'b2b', label: '2. B2B Builder', color: 'border-[#660099] text-[#660099] bg-[#660099]/10' },
                  { id: 'skilled', label: '3. Solo Tradesperson', color: 'border-[#0000CC] text-[#0000CC] bg-[#0000CC]/10' },
                  { id: 'laborer', label: '4. Auxiliary Laborer', color: 'border-[#28A745] text-[#28A745] bg-[#28A745]/10' }
                ].map(role => (
                  <button
                    key={role.id}
                    onClick={() => setActiveRole(role.id)}
                    className={`px-3 py-2 rounded-xl text-xs font-extrabold transition-all ${
                      activeRole === role.id 
                        ? `${role.color} border shadow-inner` 
                        : 'text-slate-500 hover:text-[#0000CC] hover:bg-slate-200'
                    }`}
                  >
                    {role.label}
                  </button>
                ))}
              </div>
            </div>

            {/* Dashboard Workspace */}
            <div className="bg-white border-2 border-slate-200 rounded-3xl overflow-hidden shadow-xl">
              
              {/* Browser Header Styling */}
              <div className="bg-[#F8F9FA] border-b border-slate-200 px-6 py-4 flex items-center justify-between">
                <div className="flex items-center gap-2">
                  <span className="w-3 h-3 rounded-full bg-rose-500"></span>
                  <span className="w-3 h-3 rounded-full bg-amber-400"></span>
                  <span className="w-3 h-3 rounded-full bg-[#28A745]"></span>
                  <span className="ml-3 text-xs font-mono text-slate-500">https://platform.bildest.ph/{activeRole}/workspace</span>
                </div>
                <div className="text-[10px] font-black uppercase tracking-wider text-[#0000CC] bg-[#0000CC]/10 px-3 py-1 rounded-full border border-[#0000CC]/20">
                  {activeRole === 'client' && '🟢 CLIENT DESK'}
                  {activeRole === 'b2b' && '🟣 ENTERPRISE BUILDER PORTAL'}
                  {activeRole === 'skilled' && '🔵 GIG DISPATCH SCREEN'}
                  {activeRole === 'laborer' && '🟢 STAFF REGISTRY LISTING'}
                </div>
              </div>

              {/* Workspace Contents */}
              <div className="p-6 sm:p-8 space-y-8">
                
                {/* ROLE 1: HOMEOWNER / CLIENT */}
                {activeRole === 'client' && (
                  <div className="space-y-6">
                    <div className="flex flex-col lg:flex-row lg:items-center justify-between gap-4 p-5 bg-[#0000CC]/5 border border-[#0000CC]/20 rounded-2xl">
                      <div className="space-y-1">
                        <h3 className="text-lg font-black text-[#0000CC] flex items-center gap-2">
                          <Icons.User color={COLORS.royalBlue} /> Interactive Client Panel (Free Lifetime Access)
                        </h3>
                        <p className="text-xs text-slate-600">
                          Deploy project specifications, review verified local bidders, and monitor milestone payouts.
                        </p>
                      </div>
                      <button 
                        onClick={() => { setActiveTab('simulator'); showToast("Switched to Inquiry submission page.", "info"); }}
                        style={{ backgroundColor: COLORS.yellow, color: COLORS.charcoal }}
                        className="text-xs font-black uppercase py-2.5 px-4 rounded-xl transition-all self-start shadow-md hover:opacity-90"
                      >
                        Launch Project Planner
                      </button>
                    </div>

                    <div className="grid grid-cols-1 md:grid-cols-2 gap-6">
                      
                      {/* Active Escrow Tracking */}
                      <div className="bg-[#F8F9FA] p-6 rounded-2xl border border-slate-200 space-y-4">
                        <h4 className="text-xs font-bold text-slate-500 uppercase tracking-wider pb-2 border-b border-slate-200">
                          Active Property Projects & Escrows
                        </h4>

                        {projects.map(proj => (
                          <div key={proj.id} className="bg-white p-4 rounded-xl border border-slate-200 space-y-3">
                            <div className="flex justify-between items-start">
                              <div>
                                <span className={`text-[9px] font-mono font-black px-2 py-0.5 rounded border mr-2 ${proj.type === 'B2B' ? 'bg-[#660099]/10 text-[#660099] border-[#660099]/20' : 'bg-[#0000CC]/10 text-[#0000CC] border-[#0000CC]/20'}`}>
                                  {proj.type === 'B2B' ? 'B2B Large Work' : 'Skilled Gig'}
                                </span>
                                <h5 className="text-xs font-bold text-[#212529] mt-1">{proj.title}</h5>
                                <p className="text-[10px] text-slate-500">Project Ref: {proj.id} • {proj.location}</p>
                              </div>
                              <span className="text-xs font-black text-[#0000CC]">₱{proj.budget.toLocaleString()}</span>
                            </div>

                            <div className="space-y-1.5 border-t border-slate-100 pt-3">
                              <p className="text-[10px] font-bold text-[#660099] uppercase tracking-wider">Milestone Progress (Click to confirm release of payment):</p>
                              {proj.milestones.map((m, mIdx) => (
                                <div key={mIdx} className="flex items-center justify-between text-xs bg-[#F8F9FA] p-2 rounded">
                                  <span className="text-[11px] text-slate-600">{m.label}</span>
                                  <button
                                    onClick={() => handleToggleMilestone(proj.id, mIdx)}
                                    className={`text-[10px] font-black px-2.5 py-1 rounded transition-all ${
                                      m.complete 
                                        ? 'bg-[#28A745] text-white' 
                                        : 'bg-[#FFCC00] text-[#212529] hover:opacity-90'
                                    }`}
                                  >
                                    {m.complete ? 'Released ✓' : 'Approve & Release'}
                                  </button>
                                </div>
                              ))}
                            </div>
                          </div>
                        ))}
                      </div>

                      {/* Safeguards Information */}
                      <div className="space-y-6">
                        <div className="bg-[#F8F9FA] p-6 rounded-2xl border border-slate-200 space-y-4">
                          <h4 className="text-xs font-bold text-slate-500 uppercase tracking-wider pb-2 border-b border-slate-200">
                            BilDest Client Protections
                          </h4>
                          
                          <div className="space-y-4">
                            <div className="flex gap-3">
                              <span className="text-xl">🛡️</span>
                              <div>
                                <h5 className="text-xs font-bold text-[#0000CC]">Escrow Shielding</h5>
                                <p className="text-[11px] text-slate-600 leading-relaxed">Funds remain safeguarded until verified construction benchmarks are evaluated by you. No up-front losses.</p>
                              </div>
                            </div>
                            <div className="flex gap-3">
                              <span className="text-xl">📋</span>
                              <div>
                                <h5 className="text-xs font-bold text-[#660099]">Rigorous Background Audits</h5>
                                <p className="text-[11px] text-slate-600 leading-relaxed">Every builder profile is checked against SEC corporate registration lists and Bureau of Internal Revenue database records.</p>
                              </div>
                            </div>
                          </div>
                        </div>

                        <div className="bg-[#0000CC]/5 p-6 rounded-2xl border border-[#0000CC]/20 text-center">
                          <h5 className="font-bold text-[#0000CC] text-xs">Need an custom corporate layout?</h5>
                          <p className="text-[11px] text-slate-600 mt-1">Our technical specialists will construct specifications for commercial complexes and subdivisions.</p>
                          <a href="mailto:support@bildest.ph" className="text-xs font-black text-[#660099] mt-3 block hover:underline">support@bildest.ph</a>
                        </div>
                      </div>

                    </div>
                  </div>
                )}

                {/* ROLE 2: B2B BUILDERS */}
                {activeRole === 'b2b' && (
                  <div className="space-y-6">
                    <div className="flex flex-col lg:flex-row lg:items-center justify-between gap-4 p-5 bg-[#660099]/5 border border-[#660099]/20 rounded-2xl">
                      <div className="space-y-1">
                        <h3 className="text-lg font-black text-[#660099] flex items-center gap-2">
                          <Icons.Building color={COLORS.purple} /> B2B Contractor Hub & Leads Pool
                        </h3>
                        <p className="text-xs text-slate-600">
                          Explore enterprise construction leads, secure matched clients, and deploy auxiliary crew helpers.
                        </p>
                      </div>
                    </div>

                    <div className="grid grid-cols-1 lg:grid-cols-2 gap-6">
                      
                      {/* Projects Matching Feed */}
                      <div className="bg-[#F8F9FA] p-6 rounded-2xl border border-slate-200 space-y-4">
                        <h4 className="text-xs font-bold text-slate-500 uppercase tracking-wider pb-2 border-b border-slate-200">
                          Active Enterprise Opportunities
                        </h4>

                        {projects.filter(p => p.type === 'B2B').map(proj => {
                          const calcs = calculateB2BCommission(proj.budget);
                          return (
                            <div key={proj.id} className="bg-white p-4 rounded-xl border border-slate-200 space-y-3">
                              <div className="flex justify-between items-start">
                                <div>
                                  <h5 className="text-xs font-bold text-[#212529]">{proj.title}</h5>
                                  <p className="text-[10px] text-[#0000CC]">Target Budget: ₱{proj.budget.toLocaleString()}</p>
                                </div>
                                <span className={`text-[10px] font-black px-2 py-0.5 rounded ${proj.leadFeePaid ? 'bg-[#28A745] text-white' : 'bg-slate-200 text-slate-600'}`}>
                                  {proj.leadFeePaid ? 'Contact Unlocked' : 'Locked'}
                                </span>
                              </div>

                              <p className="text-[11px] text-slate-600">{proj.description}</p>

                              {!proj.leadFeePaid ? (
                                <div className="bg-[#F8F9FA] p-3 rounded-lg border border-slate-200 flex flex-col sm:flex-row items-start sm:items-center justify-between gap-3">
                                  <div>
                                    <p className="text-[10px] font-black text-[#660099]">Upfront Lead Validation Fee Required</p>
                                    <p className="text-[9px] text-slate-500">Cost: ₱{calcs.leadFee.toLocaleString()} (Ensures client budget proof)</p>
                                  </div>
                                  <button
                                    onClick={() => handlePayLead(proj.id)}
                                    className="bg-[#0000CC] hover:bg-[#660099] text-white text-[10px] font-black uppercase px-3 py-1.5 rounded-lg transition-all"
                                  >
                                    Unlock Lead
                                  </button>
                                </div>
                              ) : (
                                <div className="bg-[#660099]/5 p-3 rounded-lg border border-[#660099]/15 text-[11px] space-y-1">
                                  <p className="text-slate-800"><strong>Properties Client:</strong> {proj.clientName}</p>
                                  <p className="text-slate-700"><strong>Success Fee:</strong> {calcs.rate}% Platform Commission (₱{calcs.commission.toLocaleString()}) upon release.</p>
                                </div>
                              )}
                            </div>
                          );
                        })}
                      </div>

                      {/* Staffing Registry matching */}
                      <div className="bg-[#F8F9FA] p-6 rounded-2xl border border-slate-200 space-y-4">
                        <div className="flex justify-between items-center pb-2 border-b border-slate-200">
                          <h4 className="text-xs font-bold text-slate-500 uppercase tracking-wider">
                            Auxiliary Labor Staffing Pool
                          </h4>
                          <span className="text-[10px] bg-[#28A745] text-white px-2.5 py-0.5 rounded font-black font-mono">
                            Referrals
                          </span>
                        </div>
                        <p className="text-[11px] text-slate-600">
                          Supplement crew benchmarks. Hire certified assistants directly under clean municipal wage protection guidelines.
                        </p>

                        <div className="space-y-2">
                          {laborers.map(laborer => (
                            <div key={laborer.id} className="bg-white p-3 rounded-xl border border-slate-200 flex items-center justify-between text-xs">
                              <div>
                                <h5 className="font-bold text-[#212529]">{laborer.name}</h5>
                                <p className="text-[10px] text-slate-500">{laborer.specialty} • {laborer.rate}</p>
                              </div>
                              <div>
                                {laborer.status === 'Available' ? (
                                  <button
                                    onClick={() => handleHireLaborerFromRegistry(laborer.id)}
                                    style={{ backgroundColor: COLORS.yellow, color: COLORS.charcoal }}
                                    className="text-[10px] font-black px-2.5 py-1.5 rounded-md hover:opacity-90 transition-all"
                                  >
                                    Assign Work
                                  </button>
                                ) : (
                                  <span className="text-[9px] text-[#28A745] bg-[#28A745]/10 px-2 py-1 rounded font-bold">Dispatched</span>
                                )}
                              </div>
                            </div>
                          ))}
                        </div>
                      </div>

                    </div>
                  </div>
                )}

                {/* ROLE 3: SOLO TRADESPERSON */}
                {activeRole === 'skilled' && (
                  <div className="space-y-6">
                    <div className="flex flex-col lg:flex-row lg:items-center justify-between gap-4 p-5 bg-[#0000CC]/5 border border-[#0000CC]/20 rounded-2xl">
                      <div className="space-y-1">
                        <h3 className="text-lg font-black text-[#0000CC] flex items-center gap-2">
                          <Icons.Wrench color={COLORS.royalBlue} /> Independent Technicians Workspace
                        </h3>
                        <p className="text-xs text-slate-600">
                          Receive rapid matched residential jobs within your municipal zones with explicit payout disclosures.
                        </p>
                      </div>
                    </div>

                    <div className="grid grid-cols-1 lg:grid-cols-2 gap-6">
                      
                      {/* Mini Job Pool Feed */}
                      <div className="bg-[#F8F9FA] p-6 rounded-2xl border border-slate-200 space-y-4">
                        <h4 className="text-xs font-bold text-slate-500 uppercase tracking-wider pb-2 border-b border-slate-200">
                          Available Gigs near San Pedro
                        </h4>

                        {projects.filter(p => p.type === 'Skilled').map(proj => {
                          const calcs = calculateSkilledCommission(proj.budget);
                          return (
                            <div key={proj.id} className="bg-white p-4 rounded-xl border border-slate-200 space-y-3">
                              <div className="flex justify-between items-start">
                                <h5 className="text-xs font-bold text-[#212529]">{proj.title}</h5>
                                <span className="text-xs font-black text-[#0000CC]">₱{proj.budget.toLocaleString()}</span>
                              </div>
                              <p className="text-[11px] text-slate-600">{proj.description}</p>

                              <div className="bg-[#F8F9FA] p-3 rounded-lg border border-slate-200 text-[11px] space-y-1 font-mono">
                                <div className="flex justify-between text-slate-500">
                                  <span>Client Budget Deposit:</span>
                                  <span>₱{proj.budget.toLocaleString()}</span>
                                </div>
                                <div className="flex justify-between text-rose-600">
                                  <span>Platform share ({calcs.rate}%):</span>
                                  <span>- ₱{calcs.commission.toLocaleString()}</span>
                                </div>
                                <div className="flex justify-between text-[#28A745] font-black border-t border-slate-200 pt-1.5 mt-1">
                                  <span>Guaranteed Net Payout:</span>
                                  <span>₱{calcs.workerEarnings.toLocaleString()}</span>
                                </div>
                              </div>

                              <button
                                onClick={() => showToast(`Successfully submitted proposal for job ${proj.id}.`, "success")}
                                style={{ backgroundColor: COLORS.yellow, color: COLORS.charcoal }}
                                className="w-full text-[10px] font-black py-2 rounded-lg transition-all hover:opacity-90 shadow-sm"
                              >
                                Accept & Dispatch
                              </button>
                            </div>
                          );
                        })}
                      </div>

                      {/* Safety Features */}
                      <div className="bg-[#F8F9FA] p-6 rounded-2xl border border-slate-200 space-y-6">
                        <h4 className="text-xs font-bold text-slate-500 uppercase tracking-wider pb-2 border-b border-slate-200">
                          Tradespeople Structural Safeties
                        </h4>

                        <div className="space-y-4">
                          
                          <div className="p-4 bg-white rounded-xl border border-slate-200 flex gap-3">
                            <span className="text-xl">💳</span>
                            <div>
                              <h5 className="text-xs font-bold text-[#0000CC]">Escrow-Backed Operations</h5>
                              <p className="text-[11px] text-slate-600 mt-1">Clients deposit full service benchmarks ahead of deployment. Payment is verified inside the platform vault.</p>
                            </div>
                          </div>

                          <div className="p-4 bg-white rounded-xl border border-slate-200 flex gap-3">
                            <span className="text-xl">⚡</span>
                            <div>
                              <h5 className="text-xs font-bold text-[#660099]">GCash & Maya Instant Settlement</h5>
                              <p className="text-[11px] text-slate-600 mt-1">Receive complete transfers within 24 hours of client validation of photographic milestone logs.</p>
                            </div>
                          </div>

                        </div>
                      </div>

                    </div>
                  </div>
                )}

                {/* ROLE 4: AUXILIARY LABORERS */}
                {activeRole === 'laborer' && (
                  <div className="space-y-6">
                    <div className="flex flex-col lg:flex-row lg:items-center justify-between gap-4 p-5 bg-[#28A745]/5 border border-[#28A745]/20 rounded-2xl">
                      <div className="space-y-1">
                        <h3 className="text-lg font-black text-[#28A745] flex items-center gap-2">
                          <Icons.Briefcase color={COLORS.green} /> Auxiliary Labor Registration Pool
                        </h3>
                        <p className="text-xs text-slate-600">
                          Register masonry, carpentry, or mechanical skills. Connect with general contractors offering legal minimum daily wages.
                        </p>
                      </div>
                    </div>

                    <div className="grid grid-cols-1 md:grid-cols-3 gap-6">
                      
                      <div className="bg-[#F8F9FA] p-5 rounded-2xl border border-slate-200 space-y-3">
                        <span className="text-2xl">👷‍♂️</span>
                        <h4 className="text-xs font-bold text-[#0000CC]">Consistent Crew Assignments</h4>
                        <p className="text-[11px] text-slate-600 leading-relaxed">
                          Secure projects cleanly. Eliminate standing outside wholesale hubs waiting for temporary day labor requests.
                        </p>
                      </div>

                      <div className="bg-[#F8F9FA] p-5 rounded-2xl border border-slate-200 space-y-3">
                        <span className="text-2xl">⚖️</span>
                        <h4 className="text-xs font-bold text-[#660099]">Guaranteed Wage Baselines</h4>
                        <p className="text-[11px] text-slate-600 leading-relaxed">
                          Hiring companies comply strictly with regional DOLE statutory frameworks, ensuring on-site security and protective equipment.
                        </p>
                      </div>

                      <div className="bg-[#F8F9FA] p-5 rounded-2xl border border-slate-200 space-y-3">
                        <span className="text-2xl">✨</span>
                        <h4 className="text-xs font-bold text-[#28A745]">Search Profile Optimization</h4>
                        <p className="text-[11px] text-slate-600 leading-relaxed">
                          Upload double character verification logs to boost placement metrics in hiring contractors search query feeds.
                        </p>
                      </div>

                    </div>
                  </div>
                )}

              </div>
            </div>

          </div>
        )}

        {/* TAB 3: PLATFORM DISPATCH SIMULATOR */}
        {activeTab === 'simulator' && (
          <div className="space-y-10 animate-fadeIn">
            <div>
              <h2 className="text-3xl font-extrabold text-[#212529]">Platform Inquiry Dispatch</h2>
              <p className="text-slate-600 text-xs sm:text-sm">
                Interact with the classification engine. Submit custom budgets to see how the platform splits jobs between B2B and Skilled pools.
              </p>
            </div>

            <div className="grid grid-cols-1 lg:grid-cols-12 gap-8">
              
              {/* Submission Box */}
              <div className="lg:col-span-5 bg-[#F8F9FA] p-6 sm:p-8 rounded-3xl border border-slate-200 space-y-6 self-start">
                <div className="flex items-center gap-2 pb-3 border-b border-slate-200">
                  <span className="p-1.5 rounded-lg bg-[#0000CC]/10 text-[#0000CC]"><Icons.Sparkles className="w-4 h-4" color={COLORS.royalBlue} /></span>
                  <h3 className="font-extrabold text-slate-800 text-sm">Post a Property Construction Need</h3>
                </div>

                <div className="bg-white p-4.5 rounded-xl text-[11px] text-slate-600 space-y-2 border border-slate-250">
                  <p className="font-bold text-[#0000CC]">⚙️ Automated System Rule:</p>
                  <p>
                    Budgets <strong className="text-[#212529]">≥ ₱500,000</strong> are cataloged as Large Scale works and matched to B2B General Builders. Budgets <strong className="text-[#212529]">&lt; ₱500,000</strong> are routed as Independent Gigs.
                  </p>
                </div>

                <form onSubmit={handleCreateProject} className="space-y-4">
                  <div>
                    <label className="block text-[10px] uppercase font-black text-slate-500 mb-1">Project Name</label>
                    <input 
                      type="text" 
                      placeholder="e.g., Bedroom Plaster & Accent Painting" 
                      className="w-full bg-white border-2 border-slate-200 rounded-xl px-4 py-2.5 text-xs text-[#212529] focus:outline-none focus:border-[#0000CC]"
                      value={newTitle}
                      onChange={(e) => setNewTitle(e.target.value)}
                    />
                  </div>

                  <div className="grid grid-cols-2 gap-4">
                    <div>
                      <label className="block text-[10px] uppercase font-black text-slate-500 mb-1">Client Name</label>
                      <input 
                        type="text" 
                        placeholder="e.g., Jose Macalintal" 
                        className="w-full bg-white border-2 border-slate-200 rounded-xl px-4 py-2.5 text-xs text-[#212529] focus:outline-none focus:border-[#0000CC]"
                        value={newClient}
                        onChange={(e) => setNewClient(e.target.value)}
                      />
                    </div>
                    <div>
                      <label className="block text-[10px] uppercase font-black text-slate-500 mb-1">Budget (₱)</label>
                      <input 
                        type="number" 
                        placeholder="e.g., 65000" 
                        className="w-full bg-white border-2 border-slate-200 rounded-xl px-4 py-2.5 text-xs text-[#212529] focus:outline-none focus:border-[#0000CC]"
                        value={newBudget}
                        onChange={(e) => setNewBudget(e.target.value)}
                      />
                    </div>
                  </div>

                  <div>
                    <label className="block text-[10px] uppercase font-black text-slate-500 mb-1">Operating Municipality</label>
                    <select 
                      className="w-full bg-white border-2 border-slate-200 rounded-xl px-4 py-2.5 text-xs text-slate-700 focus:outline-none focus:border-[#0000CC]"
                      value={newLoc}
                      onChange={(e) => setNewLoc(e.target.value)}
                    >
                      <option>Quezon City, Metro Manila</option>
                      <option>San Pedro, Calabarzon</option>
                      <option>Makati City, Metro Manila</option>
                      <option>Cebu City, Visayas</option>
                      <option>Davao City, Mindanao</option>
                    </select>
                  </div>

                  <div>
                    <label className="block text-[10px] uppercase font-black text-slate-500 mb-1">Description & Scope</label>
                    <textarea 
                      placeholder="e.g., Prepare surfaces, patch plaster holes, double layer premium anti-bacterial latex finish..." 
                      className="w-full bg-white border-2 border-slate-200 rounded-xl px-4 py-2.5 text-xs text-[#212529] focus:outline-none focus:border-[#0000CC] h-20"
                      value={newDesc}
                      onChange={(e) => setNewDesc(e.target.value)}
                    />
                  </div>

                  <button 
                    type="submit"
                    style={{ backgroundColor: COLORS.yellow, color: COLORS.charcoal }}
                    className="w-full text-xs font-black py-3 rounded-xl uppercase tracking-wider shadow-md hover:opacity-90 transition-all"
                  >
                    Post Match Request
                  </button>
                </form>
              </div>

              {/* Ledger matching display */}
              <div className="lg:col-span-7 space-y-6">
                <div className="bg-white p-6 rounded-3xl border-2 border-slate-200 space-y-4 shadow-sm">
                  <div className="flex justify-between items-center pb-2 border-b border-slate-200">
                    <h3 className="font-extrabold text-[#212529] text-sm">Real-time Platform Routing Ledger</h3>
                    <span className="text-[10px] bg-[#660099]/10 text-[#660099] border border-[#660099]/20 px-2.5 py-0.5 rounded font-mono font-black">
                      {projects.length} Entries Active
                    </span>
                  </div>

                  <div className="space-y-4">
                    {projects.map(prj => {
                      const isB2B = prj.type === "B2B";
                      const calcs = isB2B ? calculateB2BCommission(prj.budget) : calculateSkilledCommission(prj.budget);
                      return (
                        <div key={prj.id} className={`p-4 rounded-2xl border ${isB2B ? 'bg-[#660099]/5 border-[#660099]/20' : 'bg-[#0000CC]/5 border-[#0000CC]/20'} space-y-3`}>
                          
                          <div className="flex flex-wrap justify-between items-start gap-2">
                            <div>
                              <span className={`text-[9px] uppercase font-mono font-black px-2 py-0.5 rounded border mr-2 ${isB2B ? 'bg-[#660099]/10 text-[#660099] border-[#660099]/30' : 'bg-[#0000CC]/10 text-[#0000CC] border-[#0000CC]/30'}`}>
                                {isB2B ? 'B2B Contractors' : 'Skilled Tech'}
                              </span>
                              <h4 className="text-xs font-bold text-[#212529] mt-1.5">{prj.title}</h4>
                              <p className="text-[10px] text-slate-500">{prj.location} • Submitted by {prj.clientName}</p>
                            </div>
                            <div className="text-right">
                              <p className="text-xs font-black text-[#212529]">₱{prj.budget.toLocaleString()}</p>
                              <p className="text-[9px] text-[#28A745] font-black">Milestone Protected</p>
                            </div>
                          </div>

                          <p className="text-[11px] text-slate-600 leading-relaxed">{prj.description}</p>

                          {/* Dynamic Calculations box */}
                          <div className="bg-white p-3 rounded-xl border border-slate-200 grid grid-cols-1 sm:grid-cols-3 gap-3 text-xs">
                            <div>
                              <span className="text-[9px] text-slate-500 block">Commission ({calcs.rate}%):</span>
                              <strong className="text-[#28A745]">₱{calcs.commission.toLocaleString()}</strong>
                            </div>
                            {isB2B ? (
                              <>
                                <div>
                                  <span className="text-[9px] text-slate-500 block">Lead Verification Fee:</span>
                                  <strong className="text-[#0000CC]">₱{calcs.leadFee.toLocaleString()}</strong>
                                </div>
                                <div>
                                  <span className="text-[9px] text-slate-500 block">Contractor Payout:</span>
                                  <strong className="text-[#212529]">₱{calcs.contractorNet.toLocaleString()}</strong>
                                </div>
                              </>
                            ) : (
                              <>
                                <div>
                                  <span className="text-[9px] text-slate-500 block">Technician Payout:</span>
                                  <strong className="text-[#0000CC]">₱{calcs.workerEarnings.toLocaleString()}</strong>
                                </div>
                                <div>
                                  <span className="text-[9px] text-slate-500 block">Verification Status:</span>
                                  <span className="text-[10px] text-[#660099] font-black">{prj.status}</span>
                                </div>
                              </>
                            )}
                          </div>

                          {/* Interactive milestones toggles */}
                          <div className="space-y-1.5 pt-1">
                            <span className="text-[10px] uppercase font-black text-slate-400 block">Workspace Milestones:</span>
                            <div className="flex flex-wrap gap-2">
                              {prj.milestones.map((milestone, idx) => (
                                <button
                                  key={idx}
                                  onClick={() => handleToggleMilestone(prj.id, idx)}
                                  className={`text-[9px] font-black px-2.5 py-1.5 rounded-lg border transition-all ${
                                    milestone.complete 
                                      ? 'bg-[#28A745] text-white border-transparent' 
                                      : 'bg-[#F8F9FA] text-slate-600 border-slate-300 hover:bg-slate-200'
                                  }`}
                                >
                                  {milestone.label} {milestone.complete ? '✓ Released' : '× Lock'}
                                </button>
                              ))}
                            </div>
                          </div>

                        </div>
                      );
                    })}
                  </div>
                </div>
              </div>

            </div>
          </div>
        )}

        {/* TAB 4: CALCULATOR */}
        {activeTab === 'calculator' && (
          <div className="space-y-10 animate-fadeIn">
            <div>
              <h2 className="text-3xl font-extrabold text-[#212529]">Dynamic Commission & Revenue Planner</h2>
              <p className="text-slate-600 text-xs sm:text-sm">
                Interact with the platform's native variable nodes to test operational revenue models.
              </p>
            </div>

            <div className="grid grid-cols-1 lg:grid-cols-12 gap-8">
              
              {/* Sliders Box */}
              <div className="lg:col-span-7 bg-[#F8F9FA] p-6 sm:p-8 rounded-3xl border border-slate-200 space-y-8">
                
                {/* project count */}
                <div className="space-y-3">
                  <div className="flex justify-between items-center">
                    <div>
                      <h4 className="font-bold text-[#212529] text-sm">Monthly Platform Matched Jobs</h4>
                      <p className="text-xs text-slate-500">Volume of construction listings verified and closed.</p>
                    </div>
                    <span className="text-base font-mono font-black text-[#0000CC]">{simulationVolume} Projects</span>
                  </div>
                  <input 
                    type="range" 
                    min="1" 
                    max="100" 
                    step="1"
                    value={simulationVolume} 
                    onChange={(e) => setSimulationVolume(Number(e.target.value))}
                    className="w-full accent-[#0000CC] bg-slate-250 h-2 rounded-lg cursor-ew-resize"
                  />
                  <div className="flex justify-between text-[10px] text-slate-500">
                    <span>1 project</span>
                    <span>50 projects</span>
                    <span>100 projects</span>
                  </div>
                </div>

                {/* B2B ticket */}
                <div className="space-y-3">
                  <div className="flex justify-between items-center">
                    <div>
                      <h4 className="font-bold text-[#212529] text-sm">Average B2B Project Value</h4>
                      <p className="text-xs text-slate-500">Commercial builds, structural renovations, or framing work.</p>
                    </div>
                    <span className="text-base font-mono font-black text-[#660099]">₱{simulatedB2BVal.toLocaleString()}</span>
                  </div>
                  <input 
                    type="range" 
                    min="500000" 
                    max="10000000" 
                    step="100000"
                    value={simulatedB2BVal} 
                    onChange={(e) => setSimulatedB2BVal(Number(e.target.value))}
                    className="w-full accent-[#660099] bg-slate-250 h-2 rounded-lg cursor-ew-resize"
                  />
                  <div className="flex justify-between text-[10px] text-slate-500">
                    <span>₱500,000</span>
                    <span>₱5,000,000 (Average scope)</span>
                    <span>₱10,000,000+</span>
                  </div>
                </div>

                {/* Skilled Solo ticket */}
                <div className="space-y-3">
                  <div className="flex justify-between items-center">
                    <div>
                      <h4 className="font-bold text-[#212529] text-sm">Average Skilled Solo Gig Value</h4>
                      <p className="text-xs text-slate-500">Household painting, plumbing additions, localized repair.</p>
                    </div>
                    <span className="text-base font-mono font-black text-[#0000CC]">₱{simulatedSkilledVal.toLocaleString()}</span>
                  </div>
                  <input 
                    type="range" 
                    min="1000" 
                    max="100000" 
                    step="500"
                    value={simulatedSkilledVal} 
                    onChange={(e) => setSimulatedSkilledVal(Number(e.target.value))}
                    className="w-full accent-[#0000CC] bg-slate-250 h-2 rounded-lg cursor-ew-resize"
                  />
                  <div className="flex justify-between text-[10px] text-slate-500">
                    <span>₱1,000</span>
                    <span>₱50,000</span>
                    <span>₱100,000</span>
                  </div>
                </div>

                {/* Staffing Fee */}
                <div className="space-y-3">
                  <div className="flex justify-between items-center">
                    <div>
                      <h4 className="font-bold text-[#212529] text-sm">Staffing Referral Fee</h4>
                      <p className="text-xs text-slate-500">Invoiced to general builders utilizing crew expansion.</p>
                    </div>
                    <span className="text-base font-mono font-black text-[#28A745]">₱{staffingReferralFee.toLocaleString()}</span>
                  </div>
                  <input 
                    type="range" 
                    min="500" 
                    max="1500" 
                    step="100"
                    value={staffingReferralFee} 
                    onChange={(e) => setStaffingReferralFee(Number(e.target.value))}
                    className="w-full accent-[#28A745] bg-slate-250 h-2 rounded-lg cursor-ew-resize"
                  />
                  <div className="flex justify-between text-[10px] text-slate-500">
                    <span>₱500</span>
                    <span>₱1,000</span>
                    <span>₱1,500</span>
                  </div>
                </div>

              </div>

              {/* Sidebar projections */}
              <div className="lg:col-span-5 space-y-6">
                <div className="bg-white p-6 sm:p-8 rounded-3xl border-2 border-slate-200 space-y-6 shadow-sm">
                  
                  <h3 className="font-extrabold text-[#212529] text-sm pb-2 border-b border-slate-200 uppercase tracking-widest">
                    Projected Segment Breakdown
                  </h3>

                  {(() => {
                    const b2bSplit = calculateB2BCommission(simulatedB2BVal);
                    const skilledSplit = calculateSkilledCommission(simulatedSkilledVal);
                    
                    const b2bCount = Math.round(simulationVolume * 0.6);
                    const skilledCount = Math.round(simulationVolume * 0.4);
                    
                    const monthlyB2BRev = b2bCount * (b2bSplit.commission + b2bSplit.leadFee);
                    const monthlySkilledRev = skilledCount * skilledSplit.commission;
                    const monthlyLaborRev = b2bCount * staffingReferralFee; 

                    const grandMonthlyTotal = monthlyB2BRev + monthlySkilledRev + monthlyLaborRev;

                    return (
                      <div className="space-y-5">
                        
                        {/* B2B */}
                        <div className="space-y-1.5 bg-[#F8F9FA] p-4 rounded-xl border border-slate-200">
                          <div className="flex justify-between text-xs font-black text-[#660099]">
                            <span>B2B Sector ({b2bCount} Contracts)</span>
                            <span>{b2bSplit.rate}% Base</span>
                          </div>
                          <div className="flex justify-between text-[11px] text-slate-500">
                            <span>Success Commission:</span>
                            <span>₱{b2bSplit.commission.toLocaleString()}</span>
                          </div>
                          <div className="flex justify-between text-[11px] text-slate-500">
                            <span>Upfront Lead Fee:</span>
                            <span>₱{b2bSplit.leadFee.toLocaleString()}</span>
                          </div>
                          <div className="flex justify-between text-xs text-[#212529] border-t border-slate-200 pt-1.5 mt-1 font-black">
                            <span>Est. Monthly Yield:</span>
                            <span>₱{monthlyB2BRev.toLocaleString()}</span>
                          </div>
                        </div>

                        {/* Skilled */}
                        <div className="space-y-1.5 bg-[#F8F9FA] p-4 rounded-xl border border-slate-200">
                          <div className="flex justify-between text-xs font-black text-[#0000CC]">
                            <span>Skilled Solo ({skilledCount} Gigs)</span>
                            <span>{skilledSplit.rate}% Base</span>
                          </div>
                          <div className="flex justify-between text-[11px] text-slate-500">
                            <span>Avg Match Commission:</span>
                            <span>₱{skilledSplit.commission.toLocaleString()}</span>
                          </div>
                          <div className="flex justify-between text-[11px] text-slate-500">
                            <span>Technician Net Takeaway:</span>
                            <span>₱{skilledSplit.workerEarnings.toLocaleString()}</span>
                          </div>
                          <div className="flex justify-between text-xs text-[#212529] border-t border-slate-200 pt-1.5 mt-1 font-black">
                            <span>Est. Monthly Yield:</span>
                            <span>₱{monthlySkilledRev.toLocaleString()}</span>
                          </div>
                        </div>

                        {/* Staffing */}
                        <div className="space-y-1.5 bg-[#F8F9FA] p-4 rounded-xl border border-slate-200">
                          <div className="flex justify-between text-xs font-black text-[#28A745]">
                            <span>Crew Referrals Pool</span>
                            <span>Fee: ₱{staffingReferralFee}</span>
                          </div>
                          <div className="flex justify-between text-[11px] text-slate-500">
                            <span>Match Connections:</span>
                            <span>{b2bCount} laborers</span>
                          </div>
                          <div className="flex justify-between text-xs text-[#212529] border-t border-slate-200 pt-1.5 mt-1 font-black">
                            <span>Est. Monthly Yield:</span>
                            <span>₱{monthlyLaborRev.toLocaleString()}</span>
                          </div>
                        </div>

                        {/* Grand Projective Total Box */}
                        <div className="p-5 bg-[#0000CC]/5 border border-[#0000CC]/20 rounded-2xl space-y-1 text-center">
                          <span className="text-[10px] uppercase font-black text-[#0000CC] tracking-wider">Projected Gross Platform Yield</span>
                          <p className="text-3xl font-black text-[#212529]">₱{grandMonthlyTotal.toLocaleString()}</p>
                          <p className="text-[10px] text-slate-500 leading-normal pt-1">
                            Calculated assuming a standard split of 60% complex B2B developments, 40% independent technician setups, and active labor referral matching.
                          </p>
                        </div>

                      </div>
                    );
                  })()}

                </div>
              </div>

            </div>

          </div>
        )}

        {/* TAB 5: PH VETTING */}
        {activeTab === 'compliance' && (
          <div className="space-y-12 animate-fadeIn">
            
            <div className="space-y-2">
              <h2 className="text-3xl font-extrabold text-[#212529]">Regulatory Vetting Suite (Philippines)</h2>
              <p className="text-slate-600 text-xs sm:text-sm max-w-3xl">
                Rigorous operational checks aligned with the Bureau of Internal Revenue (BIR), Securities and Exchange Commission (SEC), and local Mayor permits.
              </p>
            </div>

            <div className="grid grid-cols-1 lg:grid-cols-2 gap-8">
              
              {/* B2B Vetting */}
              <div className="bg-[#F8F9FA] p-6 sm:p-8 rounded-3xl border border-slate-200 space-y-6">
                
                <div className="flex items-center gap-3.5 pb-4 border-b border-slate-200">
                  <div className="p-2 bg-[#660099]/10 text-[#660099] rounded-xl">
                    <Icons.Building className="w-5 h-5" color={COLORS.purple} />
                  </div>
                  <div>
                    <h3 className="text-base font-bold text-[#212529]">B2B Enterprise Vetting Guidelines</h3>
                    <p className="text-[11px] text-slate-500">Legitimacy proofs mandatory for general construction firms</p>
                  </div>
                </div>

                <div className="space-y-5 text-xs text-slate-600">
                  
                  <div className="flex gap-3">
                    <div className="p-1 rounded bg-[#28A745]/15 text-[#28A745] font-black h-6 w-6 flex items-center justify-center">✓</div>
                    <div>
                      <h4 className="font-bold text-[#212529] mb-0.5">SEC or DTI Registry Files</h4>
                      <p className="text-[11px] text-slate-500">Verification of active single proprietor or corporate incorporation papers to validate legal organization structures.</p>
                    </div>
                  </div>

                  <div className="flex gap-3">
                    <div className="p-1 rounded bg-[#28A745]/15 text-[#28A745] font-black h-6 w-6 flex items-center justify-center">✓</div>
                    <div>
                      <h4 className="font-bold text-[#212529] mb-0.5">LGU Mayor's Clearances & Sanitary Permits</h4>
                      <p className="text-[11px] text-slate-500">Requires proof of current sanitary, structural safety, and occupational fire clearances within their active city base.</p>
                    </div>
                  </div>

                  <div className="flex gap-3">
                    <div className="p-1 rounded bg-[#28A745]/15 text-[#28A745] font-black h-6 w-6 flex items-center justify-center">✓</div>
                    <div>
                      <h4 className="font-bold text-[#212529] mb-0.5">BIR Certificate of Registration (COR Form 2303)</h4>
                      <p className="text-[11px] text-slate-500">Verifying structural tax identification codes. Guarantees legitimate Official Receipt issuance capabilities to clients.</p>
                    </div>
                  </div>

                  <div className="flex gap-3">
                    <div className="p-1 rounded bg-[#28A745]/15 text-[#28A745] font-black h-6 w-6 flex items-center justify-center">✓</div>
                    <div>
                      <h4 className="font-bold text-[#212529] mb-0.5">SSS, PhilHealth & Pag-IBIG Mandatory Contribution Checks</h4>
                      <p className="text-[11px] text-slate-500">Ensuring on-site crew members are supported by legal local health and pension coverage.</p>
                    </div>
                  </div>

                </div>

              </div>

              {/* Skilled Vetting */}
              <div className="bg-[#F8F9FA] p-6 sm:p-8 rounded-3xl border border-slate-200 space-y-6">
                
                <div className="flex items-center gap-3.5 pb-4 border-b border-slate-200">
                  <div className="p-2 bg-[#0000CC]/10 text-[#0000CC] rounded-xl">
                    <Icons.Wrench className="w-5 h-5" color={COLORS.royalBlue} />
                  </div>
                  <div>
                    <h3 className="text-base font-bold text-[#212529]">Skilled Individual Vetting Protocols</h3>
                    <p className="text-[11px] text-slate-500">Clearances required for solo mechanics, technicians, painters, and carpenters</p>
                  </div>
                </div>

                <div className="space-y-5 text-xs text-slate-600">
                  
                  <div className="flex gap-3">
                    <div className="p-1 rounded bg-[#28A745]/15 text-[#28A745] font-black h-6 w-6 flex items-center justify-center">✓</div>
                    <div>
                      <h4 className="font-bold text-[#212529] mb-0.5">Government Identification Check</h4>
                      <p className="text-[11px] text-slate-500">Requires valid UMID, passport, or driver's license files to confirm individual identity.</p>
                    </div>
                  </div>

                  <div className="flex gap-3">
                    <div className="p-1 rounded bg-[#28A745]/15 text-[#28A745] font-black h-6 w-6 flex items-center justify-center">✓</div>
                    <div>
                      <h4 className="font-bold text-[#212529] mb-0.5">Double Customer Reference Calls</h4>
                      <p className="text-[11px] text-slate-500">BilDest support agents contact two past job clients to verify professional performance and speed.</p>
                    </div>
                  </div>

                  <div className="flex gap-3">
                    <div className="p-1 rounded bg-[#28A745]/15 text-[#28A745] font-black h-6 w-6 flex items-center justify-center">✓</div>
                    <div>
                      <h4 className="font-bold text-[#212529] mb-0.5">Workmanship Portfolio Review</h4>
                      <p className="text-[11px] text-slate-500">Solo operators upload concrete images of past plastering, piping, or wiring configurations before profiles launch.</p>
                    </div>
                  </div>

                </div>

              </div>

            </div>

            {/* flowchart map */}
            <div className="bg-[#F8F9FA] p-8 rounded-3xl border border-slate-200 space-y-6">
              <h3 className="text-lg font-black text-[#212529] text-center uppercase tracking-wider">
                BilDest Client Milestone Flow
              </h3>

              <div className="grid grid-cols-1 md:grid-cols-5 gap-6 text-center text-xs">
                
                <div className="space-y-2 bg-white p-4.5 rounded-2xl border border-slate-200 shadow-sm">
                  <span className="text-lg">📋</span>
                  <h4 className="font-bold text-[#212529]">1. Specification</h4>
                  <p className="text-[10px] text-slate-500">Client details project scopes and estimated budget structures.</p>
                </div>

                <div className="space-y-2 bg-white p-4.5 rounded-2xl border border-slate-200 shadow-sm">
                  <span className="text-lg">🤖</span>
                  <h4 className="font-bold text-[#212529]">2. Routing</h4>
                  <p className="text-[10px] text-slate-500">Classification algorithm matches inquiries to B2B or Skilled listings.</p>
                </div>

                <div className="space-y-2 bg-white p-4.5 rounded-2xl border border-slate-200 shadow-sm">
                  <span className="text-lg">🔒</span>
                  <h4 className="font-bold text-[#212529]">3. Escrow Deposit</h4>
                  <p className="text-[10px] text-slate-500">Client places full milestone value inside safe platform lockboxes.</p>
                </div>

                <div className="space-y-2 bg-white p-4.5 rounded-2xl border border-slate-200 shadow-sm">
                  <span className="text-lg">⚒️</span>
                  <h4 className="font-bold text-[#212529]">4. Validation</h4>
                  <p className="text-[10px] text-slate-500">Technicians conduct structural tasks and upload photographic evidence.</p>
                </div>

                <div className="space-y-2 bg-white p-4.5 rounded-2xl border border-slate-200 shadow-sm">
                  <span className="text-lg">💸</span>
                  <h4 className="font-bold text-[#212529]">5. Settlement</h4>
                  <p className="text-[10px] text-slate-500">Payments are released to provider, minus platform commission fees.</p>
                </div>

              </div>
            </div>

          </div>
        )}

        {/* TAB 6: SPECIFICATIONS */}
        {activeTab === 'api-docs' && (
          <div className="space-y-10 animate-fadeIn">
            <div>
              <h2 className="text-3xl font-extrabold text-[#212529]">Partner Technical Specifications</h2>
              <p className="text-slate-600 text-xs sm:text-sm">
                System architecture models and structural schemas aligned with the BelDest Technical Spec v1.0 parameters.
              </p>
            </div>

            <div className="grid grid-cols-1 lg:grid-cols-12 gap-8">
              
              {/* API schemas */}
              <div className="lg:col-span-7 bg-[#F8F9FA] p-6 sm:p-8 rounded-3xl border border-slate-200 space-y-6">
                <h3 className="font-bold text-[#212529] text-sm pb-2 border-b border-slate-200 uppercase tracking-widest">
                  Key Developer API Schemas
                </h3>

                <div className="space-y-4">
                  
                  {/* User entity */}
                  <div className="space-y-2 bg-white p-4 rounded-xl border border-slate-200">
                    <div className="flex justify-between items-center text-xs">
                      <span className="font-mono font-bold text-[#0000CC]">GET /v1/users/:user_id</span>
                      <span className="text-[10px] text-slate-400 font-mono">application/json</span>
                    </div>
                    <pre className="text-[10px] font-mono text-slate-600 overflow-x-auto whitespace-pre p-2 bg-[#F8F9FA] rounded border border-slate-200">
{`{
  "user_id": "8fa7b2a6-9c44-4861-bd38-922e96cc37ea",
  "role": "B2B_CONTRACTOR",
  "full_name": "Premium Builders Incorporated",
  "email": "contact@premiumbuilders.ph",
  "mobile": "+639178881234",
  "location": {
    "barangay": "Bel-Air",
    "city": "Makati City",
    "coordinates": [14.561, 121.032]
  },
  "verified_status": "VERIFIED",
  "rating_avg": 4.85
}`}
                    </pre>
                  </div>

                  {/* Project post */}
                  <div className="space-y-2 bg-white p-4 rounded-xl border border-slate-200">
                    <div className="flex justify-between items-center text-xs">
                      <span className="font-mono font-bold text-[#0000CC]">POST /v1/projects/create</span>
                      <span className="text-[10px] text-slate-400 font-mono">JSON payload</span>
                    </div>
                    <pre className="text-[10px] font-mono text-slate-600 overflow-x-auto whitespace-pre p-2 bg-[#F8F9FA] rounded border border-slate-200">
{`{
  "client_id": "90cc32b4-e403-4f90-8801-b51f0ee90011",
  "project_type": "LARGE_PROJECT",
  "service_category": "Renovation",
  "description": "Double-story structure wall clearing and concrete CHB fence setup...",
  "budget_range": {
    "min": 500000,
    "max": 850000,
    "currency": "PHP"
  },
  "location": {
    "barangay": "San Antonio",
    "city": "Quezon City"
  }
}`}
                    </pre>
                  </div>

                </div>
              </div>

              {/* Specs SLAs Table */}
              <div className="lg:col-span-5 bg-[#F8F9FA] p-6 sm:p-8 rounded-3xl border border-slate-200 space-y-6">
                <h3 className="font-bold text-[#212529] text-sm pb-2 border-b border-slate-200 uppercase tracking-widest">
                  Platform Metrics & SLAs
                </h3>

                <div className="space-y-4 text-xs">
                  
                  <div className="flex justify-between py-2 border-b border-slate-200">
                    <span className="text-slate-500 font-medium">Core API Uptime:</span>
                    <strong className="text-[#212529]">99.5% Monthly SLA</strong>
                  </div>

                  <div className="flex justify-between py-2 border-b border-slate-200">
                    <span className="text-slate-500 font-medium">Average Match Latency:</span>
                    <strong className="text-[#212529]">&lt; 500ms Read/Write</strong>
                  </div>

                  <div className="flex justify-between py-2 border-b border-slate-200">
                    <span className="text-slate-500 font-medium">Data Privacy Framework:</span>
                    <strong className="text-[#0000CC]">PH R.A. 10173 Compliant</strong>
                  </div>

                  <div className="flex justify-between py-2 border-b border-slate-200">
                    <span className="text-slate-500 font-medium">Digital Escrow Protection:</span>
                    <strong className="text-[#212529]">PCI DSS Level 1</strong>
                  </div>

                  <div className="flex justify-between py-2 border-b border-slate-200">
                    <span className="text-slate-500 font-medium">Disbursement Timelines:</span>
                    <strong className="text-[#0000CC]">Within 24 Hours</strong>
                  </div>

                  <div className="bg-white p-4 rounded-xl border border-slate-200 shadow-sm">
                    <h5 className="font-bold text-[#212529] text-[11px] mb-1">Architecture Hosting Zone</h5>
                    <p className="text-[10px] text-slate-500 leading-relaxed">
                      AWS Southeast Asia ap-southeast-1 clusters minimize database propagation delays across Luzon, Visayas, and Mindanao.
                    </p>
                  </div>

                </div>
              </div>

            </div>

          </div>
        )}

      </main>

      {/* Footer styled beautifully with Deep Royal Blue and yellow/white high-contrast items */}
      <footer className="bg-[#0000CC] text-white border-t-4 border-[#FFCC00] mt-20">
        <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-12 flex flex-col md:flex-row items-center justify-between gap-6">
          
          <div className="flex items-center gap-3">
            <div className="w-8 h-8 bg-white rounded-md p-1">
              <svg viewBox="0 0 500 500" className="w-full h-full">
                <path d="M 235,30 L 70,125 L 70,375 L 235,470 L 235,370 L 140,315 L 140,270 L 210,230 L 140,190 L 140,145 L 235,90 Z" fill={COLORS.purple} />
                <path d="M 265,30 L 430,125 L 430,375 L 265,470 L 265,90 L 360,145 L 360,315 L 265,370 Z" fill={COLORS.royalBlue} />
                <circle cx="250" cy="270" r="45" fill={COLORS.white} />
                <path d="M 160,250 L 250,150 L 340,250 L 320,265 L 250,185 L 180,265 Z" fill="#000000" stroke={COLORS.white} strokeWidth="8" />
              </svg>
            </div>
            <div>
              <span className="font-black text-white block text-sm">BilDest Consolidated Platforms</span>
              <p className="text-[10px] text-[#FFCC00] font-bold">© 2026 BilDest. Fully compliant with PH E-Commerce Framework Codes.</p>
            </div>
          </div>

          <div className="flex flex-wrap gap-4 text-xs font-bold uppercase tracking-wider justify-center">
            <button onClick={() => setActiveTab('home')} className="text-white hover:text-[#FFCC00] transition-all">Overview</button>
            <button onClick={() => setActiveTab('ecosystem')} className="text-white hover:text-[#FFCC00] transition-all">Portals</button>
            <button onClick={() => setActiveTab('simulator')} className="text-white hover:text-[#FFCC00] transition-all">Dispatcher</button>
            <button onClick={() => setActiveTab('calculator')} className="text-white hover:text-[#FFCC00] transition-all">Calculations</button>
            <button onClick={() => setActiveTab('compliance')} className="text-white hover:text-[#FFCC00] transition-all">Vetting</button>
          </div>

        </div>
      </footer>

    </div>
  );
}