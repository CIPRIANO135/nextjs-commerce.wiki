Welcome to the nextjs-commerce wiki!

  import React, { useMemo, useState } from "react";
import { motion } from "framer-motion";
import { Briefcase, Building2, FileText, Mail, MapPin, Phone, Search, Send, Users, ChevronRight, UploadCloud, CheckCircle2, ShieldCheck } from "lucide-react";
import { Button } from "@/components/ui/button";
import { Card, CardContent, CardDescription, CardHeader, CardTitle } from "@/components/ui/card";
import { Input } from "@/components/ui/input";
import { Textarea } from "@/components/ui/textarea";
import { Badge } from "@/components/ui/badge";
import { Select, SelectContent, SelectItem, SelectTrigger, SelectValue } from "@/components/ui/select";
import { Dialog, DialogContent, DialogDescription, DialogHeader, DialogTitle, DialogTrigger } from "@/components/ui/dialog";

// === Mock data (înlocuiește cu integrare reală mai târziu) ===
const JOBS = [
  {
    id: "1",
    title: "Software Engineer (React/Node)",
    company: "TechFlow",
    location: "București",
    type: "Full-time",
    category: "IT",
    postedAt: "2025-08-28",
    description:
      "Construiește aplicații web moderne în React & Node. Mediu Agile, echipă mică, buget de training.",
  },
  {
    id: "2",
    title: "Specialist Resurse Umane",
    company: "RetailPlus",
    location: "Cluj-Napoca",
    type: "Full-time",
    category: "HR",
    postedAt: "2025-08-20",
    description:
      "Coordonare recrutare, onboarding și relații angajați. Experiență 2+ ani, Excel intermediar.",
  },
  {
    id: "3",
    title: "Operator Logistică",
    company: "TransLogix",
    location: "Timișoara",
    type: "Schimburi",
    category: "Logistică",
    postedAt: "2025-08-30",
    description:
      "Recepție marfă, gestionare stocuri, utilizare scanner. Program în schimburi, tichete de masă.",
  },
  {
    id: "4",
    title: "Contabil Senior",
    company: "FinExpert",
    location: "Iași",
    type: "Full-time",
    category: "Financiar",
    postedAt: "2025-08-18",
    description:
      "Situații financiare, declarații fiscale, coordonare juniori. CECCAR reprezintă un avantaj.",
  },
];

const CATEGORIES = ["Toate", "IT", "HR", "Logistică", "Financiar"];
const TYPES = ["Toate", "Full-time", "Part-time", "Schimburi", "Contract"];
const LOCATIONS = ["Toate", "București", "Cluj-Napoca", "Iași", "Timișoara"];

// === Helper components ===
const Section = ({ id, children, className = "" }) => (
  <section id={id} className={`max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 ${className}`}>{children}</section>
);

const Stat = ({ icon: Icon, value, label }) => (
  <div className="flex items-center gap-4">
    <div className="p-2 rounded-2xl shadow-sm border bg-white"><Icon className="w-6 h-6" /></div>
    <div>
      <div className="text-2xl font-semibold leading-none">{value}</div>
      <div className="text-sm text-muted-foreground">{label}</div>
    </div>
  </div>
);

// === Main Component ===
export default function RecruitmentLanding() {
  const [query, setQuery] = useState("");
  const [category, setCategory] = useState("Toate");
  const [type, setType] = useState("Toate");
  const [location, setLocation] = useState("Toate");
  const [applyFor, setApplyFor] = useState(null);
  const [cvFileName, setCvFileName] = useState("");
  const [privacyOpen, setPrivacyOpen] = useState(false);

  const filteredJobs = useMemo(() => {
    return JOBS.filter((j) => {
      const matchesQuery = [j.title, j.company, j.description].join(" ").toLowerCase().includes(query.toLowerCase());
      const matchesCat = category === "Toate" || j.category === category;
      const matchesType = type === "Toate" || j.type === type;
      const matchesLoc = location === "Toate" || j.location === location;
      return matchesQuery && matchesCat && matchesType && matchesLoc;
    });
  }, [query, category, type, location]);

  return (
    <div className="min-h-screen bg-gradient-to-b from-white to-slate-50 text-slate-900">
      {/* Nav */}
      <header className="sticky top-0 z-40 backdrop-blur bg-white/70 border-b">
        <div className="max-w-6xl mx-auto flex items-center justify-between px-4 sm:px-6 lg:px-8 h-16">
          <a href="#home" className="font-bold text-xl tracking-tight flex items-center gap-2"><Users className="w-5 h-5"/> Nicoleta Elena Miracol SRL</a>
          <nav className="hidden md:flex items-center gap-6 text-sm">
            <a href="#jobs" className="hover:underline">Joburi</a>
            <a href="#candidates" className="hover:underline">Candidați</a>
            <a href="#employers" className="hover:underline">Angajatori</a>
            <a href="#about" className="hover:underline">Despre</a>
            <a href="#contact" className="hover:underline">Contact</a>
          </nav>
          <div className="flex items-center gap-2">
            <Dialog open={privacyOpen} onOpenChange={setPrivacyOpen}>
              <DialogTrigger asChild>
                <Button variant="outline" size="sm" className="hidden sm:inline-flex"><ShieldCheck className="w-4 h-4 mr-2"/>GDPR</Button>
              </DialogTrigger>
              <DialogContent className="max-w-2xl">
                <DialogHeader>
                  <DialogTitle>Politică de confidențialitate (GDPR)</DialogTitle>
                  <DialogDescription>
                    Colectăm CV-uri și date personale exclusiv pentru scopuri de recrutare. Datele sunt păstrate maximum 24 luni sau până la retragerea consimțământului.
                    Ai dreptul de acces, rectificare și ștergere. Pentru solicitări: privacy@miracol.ro
                  </DialogDescription>
                </DialogHeader>
              </DialogContent>
            </Dialog>
            <a href="#jobs"><Button size="sm"><Briefcase className="w-4 h-4 mr-2"/>Caută job</Button></a>
          </div>
        </div>
      </header>

      {/* Hero */}
      <Section id="home" className="pt-16 pb-12">
        <div className="grid md:grid-cols-2 gap-10 items-center">
          <div>
            <motion.h1 initial={{opacity:0, y:10}} animate={{opacity:1,y:0}} transition={{duration:0.5}} className="text-3xl sm:text-5xl font-bold leading-tight">
              Conectăm companiile cu oamenii potriviți
            </motion.h1>
            <p className="mt-4 text-muted-foreground">
              Nicoleta Elena Miracol SRL este agenția ta de recrutare: rapid, transparent și orientat pe rezultate.
              Trimite-ne CV-ul sau cere o ofertă pentru a începe.
            </p>
            <div className="mt-6 flex flex-wrap gap-3">
              <a href="#jobs"><Button size="lg"><Search className="w-4 h-4 mr-2"/>Vezi joburi</Button></a>
              <a href="#employers"><Button size="lg" variant="outline"><Building2 className="w-4 h-4 mr-2"/>Soluții pentru companii</Button></a>
            </div>
            <div className="mt-8 grid grid-cols-2 sm:grid-cols-4 gap-6">
              <Stat icon={Briefcase} value="150+" label="Joburi acoperite/an" />
              <Stat icon={Users} value="98%" label="Rata de retenție" />
              <Stat icon={Building2} value="80+" label="Clienți activi" />
              <Stat icon={CheckCircle2} value="7 zile" label="Time-to-first-candidate" />
            </div>
          </div>
        </div>
      </Section>

      {/* Contact Section */}
      <Section id="contact" className="py-16">
        <Card>
          <CardHeader>
            <CardTitle>Contactează-ne</CardTitle>
            <CardDescription>Date oficiale de contact pentru Nicoleta Elena Miracol SRL</CardDescription>
          </CardHeader>
          <CardContent className="space-y-4">
            <div className="flex items-center gap-2"><MapPin className="w-5 h-5"/> Str. Principală, Nr. 49, Sat Cruceni, Comuna Foeni, Jud. Timiș, România (307176)</div>
            <div className="flex items-center gap-2"><Phone className="w-5 h-5"/> 0723 762 708</div>
            <div className="flex items-center gap-2"><Mail className="w-5 h-5"/> <a href="mailto:nicoletafogarasi3@gmail.com">nicoletafogarasi3@gmail.com</a></div>
          </CardContent>
        </Card>
      </Section>

      <footer className="border-t py-8 mt-12">
        <Section id="footer" className="flex flex-col sm:flex-row items-center justify-between gap-3 text-sm text-muted-foreground">
          <span>© {new Date().getFullYear()} Nicoleta Elena Miracol SRL (CUI: 50561905). Toate drepturile rezervate. | Tel: 0723 762 708 | Email: nicoletafogarasi3@gmail.com</span>
          <div className="flex items-center gap-4">
            <button className="hover:underline" onClick={()=>setPrivacyOpen(true)}>Politica de confidențialitate</button>
            <a className="hover:underline" href="#">Termeni & Condiții</a>
          </div>
        </Section>
      </footer>

      {/* Apply dialog etc... */}
    </div>
  );
}

