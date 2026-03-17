export default function GeobronWebsite() {
  const services = [
    {
      title: 'Geotechnisch advies',
      text: 'Praktisch en onderbouwd advies voor bodem, fundering en terreinontwikkeling.',
      icon: '📍',
    },
    {
      title: 'Onderzoek & analyse',
      text: 'Heldere rapportages, meetgegevens en interpretaties voor betrouwbare besluitvorming.',
      icon: '📊',
    },
    {
      title: 'Projectbegeleiding',
      text: 'Van verkenning tot uitvoering: één partner die overzicht en kwaliteit bewaakt.',
      icon: '🛠️',
    },
  ];

  const strengths = [
    'Technisch sterk en praktisch uitvoerbaar',
    'Duidelijke communicatie zonder onnodig jargon',
    'Betrouwbare planning en korte lijnen',
    'Maatwerk voor infra, bouw en gebiedsontwikkeling',
  ];

  return (
    <div className="min-h-screen bg-slate-950 text-white">
      <header className="sticky top-0 z-30 border-b border-white/10 bg-slate-950/80 backdrop-blur">
        <div className="mx-auto flex max-w-7xl items-center justify-between px-6 py-4 lg:px-8">
          <div className="flex items-center gap-3">
            <div className="flex h-10 w-10 items-center justify-center rounded-2xl bg-emerald-500/20 text-lg shadow-lg ring-1 ring-emerald-400/30">
              G
            </div>
            <div>
              <div className="text-lg font-semibold tracking-wide">Geobron</div>
              <div className="text-xs text-slate-400">Geo • Bodem • Advies</div>
            </div>
          </div>

          <nav className="hidden items-center gap-8 text-sm text-slate-300 md:flex">
            <a href="#diensten" className="transition hover:text-white">Diensten</a>
            <a href="#over" className="transition hover:text-white">Over ons</a>
            <a href="#contact" className="transition hover:text-white">Contact</a>
          </nav>

          <a
            href="#contact"
            className="rounded-2xl bg-emerald-500 px-4 py-2 text-sm font-medium text-slate-950 shadow-lg shadow-emerald-500/20 transition hover:-translate-y-0.5 hover:bg-emerald-400"
          >
            Offerte aanvragen
          </a>
        </div>
      </header>

      <main>
        <section className="relative overflow-hidden">
          <div className="absolute inset-0 bg-[radial-gradient(circle_at_top_right,rgba(16,185,129,0.18),transparent_35%),radial-gradient(circle_at_bottom_left,rgba(59,130,246,0.16),transparent_28%)]" />
          <div className="mx-auto grid max-w-7xl gap-12 px-6 py-20 lg:grid-cols-2 lg:px-8 lg:py-28">
            <div className="relative z-10">
              <div className="mb-6 inline-flex items-center gap-2 rounded-full border border-emerald-400/20 bg-emerald-400/10 px-4 py-2 text-sm text-emerald-300">
                Nieuwe generatie geo-expertise
              </div>
              <h1 className="max-w-3xl text-4xl font-semibold leading-tight tracking-tight text-white md:text-6xl">
                Sterke beslissingen beginnen met een {
                  <span className="text-emerald-400">solide ondergrond</span>
                }
              </h1>
              <p className="mt-6 max-w-2xl text-lg leading-8 text-slate-300">
                Geobron ondersteunt bouw-, infra- en gebiedsontwikkelingsprojecten met geotechnisch advies,
                bodeminzichten en duidelijke rapportages. Technisch scherp, praktisch toepasbaar en gericht op resultaat.
              </p>

              <div className="mt-8 flex flex-col gap-4 sm:flex-row">
                <a
                  href="#contact"
                  className="rounded-2xl bg-emerald-500 px-6 py-3 text-center font-medium text-slate-950 shadow-xl shadow-emerald-500/20 transition hover:-translate-y-0.5 hover:bg-emerald-400"
                >
                  Plan een kennismaking
                </a>
                <a
                  href="#diensten"
                  className="rounded-2xl border border-white/15 bg-white/5 px-6 py-3 text-center font-medium text-white transition hover:bg-white/10"
                >
                  Bekijk onze diensten
                </a>
              </div>

              <div className="mt-10 grid max-w-xl grid-cols-3 gap-4">
                {[
                  ['Praktisch', 'Advies met impact'],
                  ['Snel', 'Korte lijnen'],
                  ['Betrouwbaar', 'Duidelijke oplevering'],
                ].map(([title, sub]) => (
                  <div key={title} className="rounded-2xl border border-white/10 bg-white/5 p-4 shadow-lg shadow-black/10">
                    <div className="text-lg font-semibold">{title}</div>
                    <div className="mt-1 text-sm text-slate-400">{sub}</div>
                  </div>
                ))}
              </div>
            </div>

            <div className="relative z-10 flex items-center justify-center">
              <div className="w-full max-w-xl rounded-[2rem] border border-white/10 bg-white/5 p-5 shadow-2xl shadow-emerald-900/20 backdrop-blur">
                <div className="rounded-[1.5rem] border border-white/10 bg-slate-900 p-6">
                  <div className="flex items-center justify-between">
                    <div>
                      <div className="text-sm text-slate-400">Projectoverzicht</div>
                      <div className="mt-1 text-2xl font-semibold">Ondergrond in beeld</div>
                    </div>
                    <div className="rounded-2xl bg-emerald-500/15 px-3 py-2 text-sm text-emerald-300">
                      Live inzicht
                    </div>
                  </div>

                  <div className="mt-8 space-y-4">
                    <div className="rounded-2xl border border-white/10 bg-slate-950 p-4">
                      <div className="flex items-center justify-between text-sm">
                        <span className="text-slate-400">Bodemprofiel</span>
                        <span className="text-emerald-300">Geanalyseerd</span>
                      </div>
                      <div className="mt-3 h-3 rounded-full bg-white/10">
                        <div className="h-3 w-[82%] rounded-full bg-emerald-400" />
                      </div>
                    </div>

                    <div className="grid grid-cols-2 gap-4">
                      <div className="rounded-2xl border border-white/10 bg-slate-950 p-4">
                        <div className="text-sm text-slate-400">Risico-inschatting</div>
                        <div className="mt-2 text-3xl font-semibold">Laag</div>
                        <div className="mt-1 text-sm text-slate-500">Op basis van huidige data</div>
                      </div>
                      <div className="rounded-2xl border border-white/10 bg-slate-950 p-4">
                        <div className="text-sm text-slate-400">Rapportage</div>
                        <div className="mt-2 text-3xl font-semibold">48u</div>
                        <div className="mt-1 text-sm text-slate-500">Indicatieve doorlooptijd</div>
                      </div>
                    </div>

                    <div className="rounded-2xl border border-white/10 bg-slate-950 p-4">
                      <div className="text-sm text-slate-400">Toepassingen</div>
                      <div className="mt-3 flex flex-wrap gap-2 text-sm">
                        {['Bouwlocaties', 'Infra', 'Fundering', 'Gebiedsontwikkeling'].map((item) => (
                          <span key={item} className="rounded-full border border-white/10 bg-white/5 px-3 py-1.5 text-slate-300">
                            {item}
                          </span>
                        ))}
                      </div>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </section>

        <section id="diensten" className="mx-auto max-w-7xl px-6 py-20 lg:px-8">
          <div className="max-w-2xl">
            <div className="text-sm font-medium uppercase tracking-[0.18em] text-emerald-400">Diensten</div>
            <h2 className="mt-3 text-3xl font-semibold tracking-tight md:text-4xl">
              Onderbouwde oplossingen voor complexe projecten
            </h2>
            <p className="mt-4 text-lg text-slate-400">
              Geobron combineert technisch inzicht met een praktische aanpak. Zo weet je snel waar je staat en welke vervolgstap verantwoord is.
            </p>
          </div>

          <div className="mt-12 grid gap-6 md:grid-cols-3">
            {services.map((service) => (
              <div
                key={service.title}
                className="group rounded-[2rem] border border-white/10 bg-white/5 p-6 shadow-xl shadow-black/10 transition hover:-translate-y-1 hover:border-emerald-400/30 hover:bg-white/7"
              >
                <div className="flex h-14 w-14 items-center justify-center rounded-2xl bg-emerald-500/15 text-2xl ring-1 ring-emerald-400/20">
                  {service.icon}
                </div>
                <h3 className="mt-6 text-xl font-semibold">{service.title}</h3>
                <p className="mt-3 leading-7 text-slate-400">{service.text}</p>
              </div>
            ))}
          </div>
        </section>

        <section id="over" className="border-y border-white/10 bg-white/5">
          <div className="mx-auto grid max-w-7xl gap-12 px-6 py-20 lg:grid-cols-[1.2fr_0.8fr] lg:px-8">
            <div>
              <div className="text-sm font-medium uppercase tracking-[0.18em] text-emerald-400">Over Geobron</div>
              <h2 className="mt-3 text-3xl font-semibold tracking-tight md:text-4xl">
                Deskundigheid vanuit de bron
              </h2>
              <p className="mt-6 max-w-3xl text-lg leading-8 text-slate-300">
                Wij geloven dat goed advies begint met heldere analyse en eerlijke communicatie. Daarom levert Geobron niet alleen technische rapporten, maar vooral bruikbare inzichten waarop opdrachtgevers direct kunnen sturen.
              </p>
              <p className="mt-4 max-w-3xl text-lg leading-8 text-slate-400">
                Of het nu gaat om een eerste verkenning, een risicoanalyse of projectbegeleiding in uitvoering: wij werken zorgvuldig, snel en met focus op kwaliteit.
              </p>
            </div>

            <div className="rounded-[2rem] border border-white/10 bg-slate-900 p-6 shadow-2xl shadow-black/20">
              <div className="text-lg font-semibold">Waarom opdrachtgevers voor ons kiezen</div>
              <div className="mt-6 space-y-4">
                {strengths.map((item) => (
                  <div key={item} className="flex items-start gap-3 rounded-2xl border border-white/10 bg-white/5 p-4">
                    <div className="mt-0.5 flex h-6 w-6 items-center justify-center rounded-full bg-emerald-500/20 text-sm text-emerald-300">
                      ✓
                    </div>
                    <div className="text-slate-300">{item}</div>
                  </div>
                ))}
              </div>
            </div>
          </div>
        </section>

        <section id="contact" className="mx-auto max-w-7xl px-6 py-20 lg:px-8">
          <div className="grid gap-8 lg:grid-cols-[1fr_1fr]">
            <div>
              <div className="text-sm font-medium uppercase tracking-[0.18em] text-emerald-400">Contact</div>
              <h2 className="mt-3 text-3xl font-semibold tracking-tight md:text-4xl">
                Klaar om uw project stevig neer te zetten?
              </h2>
              <p className="mt-4 max-w-2xl text-lg leading-8 text-slate-400">
                Neem contact op voor een kennismaking, offerte of inhoudelijke vraag. We denken graag mee over de juiste aanpak voor uw locatie of projectfase.
              </p>
            </div>

            <div className="rounded-[2rem] border border-white/10 bg-white/5 p-6 shadow-2xl shadow-black/10">
              <div className="grid gap-4 sm:grid-cols-2">
                <input
                  placeholder="Naam"
                  className="rounded-2xl border border-white/10 bg-slate-950 px-4 py-3 text-white placeholder:text-slate-500 focus:outline-none focus:ring-2 focus:ring-emerald-400"
                />
                <input
                  placeholder="Bedrijf"
                  className="rounded-2xl border border-white/10 bg-slate-950 px-4 py-3 text-white placeholder:text-slate-500 focus:outline-none focus:ring-2 focus:ring-emerald-400"
                />
                <input
                  placeholder="E-mailadres"
                  className="rounded-2xl border border-white/10 bg-slate-950 px-4 py-3 text-white placeholder:text-slate-500 focus:outline-none focus:ring-2 focus:ring-emerald-400 sm:col-span-2"
                />
                <textarea
                  placeholder="Vertel kort iets over uw project of vraag"
                  rows={5}
                  className="rounded-2xl border border-white/10 bg-slate-950 px-4 py-3 text-white placeholder:text-slate-500 focus:outline-none focus:ring-2 focus:ring-emerald-400 sm:col-span-2"
                />
              </div>

              <button className="mt-4 w-full rounded-2xl bg-emerald-500 px-6 py-3 font-medium text-slate-950 transition hover:bg-emerald-400">
                Verstuur aanvraag
              </button>

              <div className="mt-4 text-sm text-slate-500">
                Voorbeeldcontact: info@geobron.nl • +31 (0)6 12 34 56 78
              </div>
            </div>
          </div>
        </section>
      </main>

      <footer className="border-t border-white/10 bg-slate-950">
        <div className="mx-auto flex max-w-7xl flex-col gap-4 px-6 py-8 text-sm text-slate-500 md:flex-row md:items-center md:justify-between lg:px-8">
          <div>© 2026 Geobron. Alle rechten voorbehouden.</div>
          <div className="flex gap-6">
            <a href="#" className="hover:text-slate-300">Privacy</a>
            <a href="#" className="hover:text-slate-300">Algemene voorwaarden</a>
            <a href="#contact" className="hover:text-slate-300">Contact</a>
          </div>
        </div>
      </footer>
    </div>
  );
}
