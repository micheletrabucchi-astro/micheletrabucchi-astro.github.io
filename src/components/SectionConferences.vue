<script setup>
  import AccordionPanel from './AccordionPanel.vue';
  import Talk from './Talk.vue';
  //
  defineProps({
    title: {
      type: String,
      default: ""
    },
    bgcolor: {
      type: String,
      default: "rgba(255, 255, 255, 1)"
    }
  })
</script>
<!-- ####################################################################### -->
<template>
  <div class="section-box">
    <h2 class="title">{{ title }}</h2>
    <div class="content">
      <slot></slot>
    </div>
    <!--  -->
    <AccordionPanel
      aria-title="eas_2026"
      handle="(2026)"
      title="Lausanne — EAS 2026">
      <Talk
        eventTitle="European Astronomical Society Annual Meeting"
        eventSubtitle="Session 3d : The stellar route to H0: not only Classical Cepheids"
        eventLocation="Lausanne (Switzerland)"
        eventUrl="https://eas.unige.ch/EAS2026/"
        talkTitle="The period-luminosity relations of Miras and LPVs: models and interpretation"
        talkType="Invited Talk"
        eventImagePath="/images/eas-lausanne-2026.jpg"
        talkPdfPath=""
        flexDir="row"
        >
        Long-Period Variables (LPVs), including Miras, are pulsating, evolved low- to intermediate-mass stars showing photometric and radial velocity variability with periods from several days up to a few years. They represent promising distance indicators, in particular in the context of the Hubble tension, as they follow period-luminosity relations (PLRs). Yet, due to the multi-periodic nature of these stars, the latter exhibit a complex pattern, further complicated by the still poorly-understood Long-Secondary Period (LSP) phenomenon. 1D stellar pulsation models, both linear and hydrodynamic, have been crucial to attain a self-consistent understanding of LPVs, in particular in combination with synthetic models of resolved stellar populations. This approach shed light on the non-linear feedback of pulsation on the envelope structure and the existence of distinct driving mechanisms behind the pulsation of LPVs, and on how these affect the PLRs. In this talk I will review the role of pulsation modelling in the interpretation of the complexity of the observed features of LPV, focusing on their PLRs. I will also give an overview of ongoing work aimed at providing solid theoretical grounds for astrophysical applications of LPVs, including distance and age estimations, in view of the massive wealth of observational data expected for the coming years, in particular from the Gaia DR4 and the Rubin Observatory’s LSST.
      </Talk>
    </AccordionPanel>
    <!--  -->
    <AccordionPanel
      aria-title="exwings"
      handle="(2026)"
      title="Uppsala — EXWINGS Project Workshop">
      <Talk
        eventTitle="EXWINGS Project Workshop 2026"
        eventSubtitle="Department of Physics and Astronomy, Uppsala University"
        eventLocation="Uppsala (Sweden)"
        eventUrl="https://www.astro.uu.se/exwings/files/EXWINGS_workshop_2026_booklet.pdf"
        talkTitle="Pulsation and evolution of AGB stars: present and future of 1D models"
        talkType="Contributed Talk"
        eventImagePath="/images/exwings.jpg"
        talkPdfPath=""
        flexDir="row-reverse"
        >
      </Talk>
    </AccordionPanel>
    <!--  -->
    <AccordionPanel
      aria-title="seminar_uppsala_chalmers"
      handle="(2026)"
      title="Seminar @ Uppsala Universitet & Chalmers Tekniska Högskola">
      <Talk
        eventTitle="Invited Seminar"
        eventSubtitle="Uppsala University & Chalmers University of Technology"
        eventLocation="Uppsala & Göteborg (Sweden)"
        eventUrl=""
        talkTitle="Understanding the Complexity of Long-Period Variables"
        talkType=""
        eventImagePath="/images/talk-bg.jpg"
        talkPdfPath=""
        flexDir="row"
        >
        Long-Period Variable stars (LPVs) have been studied by western astronomers for over four centuries, at least since the first documented report of the brightness changes of Mira, the prototype of the homonymous sub-type of LPVs. Nowadays, we understand them to be stars born with about 1-10 times the solar mass at birth, currently experiencing the terminal stages of their evolution, namely the Asymptotic Giant Branch (AGB). Intrinsically very bright, these fascinating objects contribute substantially to the integrated luminosity and the spectral energy distribution of unresolved stellar populations, especially at infrared wavelengths, and play a crucial role in the enrichment of the interstellar medium in dust and nucleosynthesis products. Moreover, they follow period-luminosity and period-age relations with promising applications as standard candles and age tracers, especially in the modern era of large-scale time-domain surveys such as Gaia and the Rubin Observatory’s LSST. Yet, a comprehensive understanding of their behavior remains elusive, primarily because it emerges from a combination of strongly intertwined physical processes (convection, pulsation, dust formation, stellar winds, binary interactions), such that the standard assumptions made in stellar modeling often break down. This seminar is intended to convey a general overview of the properties of LPVs in order to appreciate their complexity, in light of the most recent results and in view of future challenges.
      </Talk>
    </AccordionPanel>
    <!--  -->
    <AccordionPanel
      aria-title="whyagb5"
      handle="(2025)"
      title="Santiago — Why galaxies care about AGB stars V">
      <Talk
        eventTitle="Why Galaxies care about AGB stars V"
        eventSubtitle="3D winds in the cosmic matter cycle"
        eventLocation="CEPAL Headquarters, Vitacura, Santiago (Chile)"
        eventUrl="https://www.eso.org/sci/meetings/2025/whygalaxiescareaboutAGB.html"
        talkTitle="Pulsation and variability in AGB stars: challenges and opportunities in the era of Gaia and LSST"
        talkType="Invited Talk"
        eventImagePath="/images/Poster_AGB.jpg"
        talkPdfPath=""
        flexDir="row-reverse"
        >
        Asymptotic Giant Branch stars experience periodic time variability in diverse forms and under the drive of various mechanisms, primarily stellar oscillations and binarity. With the advent of large-scale, optical time domain surveys, understanding of these so-called long-period variables (LPVs) progressed enormously during the past few decades, confirming the critical evolutionary role of pulsation in very evolved stars. Combined with state-of-the art evolutionary, population-synthesis and pulsation models, these observations shed light on how the evolving structure of AGB stars results in the complex pattern of LPV period-luminosity relations we observe in the Milky Way and neighboring galaxies, with promising applications as distance and age indicators. Large-amplitude pulsation favors dust-formation and the onset of copious mass loss, which terminates the AGB evolution, pollutes the interstellar medium, and can interact with unseen substellar companions to produce yet another kind of periodic variability, the enigmatic Long Secondary Periods (LSPs). As we are still experiencing the Gaia revolution, we enter the era of Rubin-LSST, expected to bring time-domain astrophysics to a whole new level. In this talk I will discuss the current understanding of LPVs, the theoretical challenges involved in modelling these objects, and the opportunities they present us for mapping the local Universe and attaining a better understanding of stellar physics and evolution.
      </Talk>
    </AccordionPanel>
    <!--  -->
    <AccordionPanel
      aria-title="lssteu7"
      handle="(2025)"
      title="Poznań — LSST@Europe 7">
      <Talk
        eventTitle="LSST@Europe 7"
        eventSubtitle=""
        eventLocation="Collegium Iuridicum Novum, Poznań (Poland)"
        eventUrl="https://lsst-europe7.syskonf.pl/"
        talkTitle="A study of pulsating AGB stars powered by Rubin-LSST-driven collaborations"
        talkType="Contributed Talk"
        eventImagePath="/images/poznan.jpg"
        talkPdfPath=""
        flexDir="row"
        >
        Low- to intermediate-mass stars end their lives developing long-period pulsation, a crucial evolutionary ingredient with powerful astrophysical applications. The 10-years Rubin-LSST survey will enable new scientific exploitation of these stars, requiring solid theoretical support. I will present ongoing work based on hydrodynamical pulsation coupled with resolved stellar population synthesis tools, an approach successfully applied to study the period-luminosity (PL) and period-age relations of Mira variables, and to characterize the interplay between stellar evolution, pulsation, and mass loss. A comprehensive upgrade of the models is being pursued with computational resources offered by the University of Rijeka, via a collaboration developed in LSST@Europe meetings. I will present this work, its planned outputs (focusing on Rubin-LSST-related products), and the expected impact, from the characterization of pulsating carbon stars to the metallicity dependence of the Mira PL relation.
      </Talk>
    </AccordionPanel>
    <!--  -->
    <AccordionPanel
      aria-title="lsst_regional_4"
      handle="(2025)"
      title="Budapest — The 4th LSST Regional Workshop">
      <Talk
        eventTitle="The 4th LSST Regional Workshop"
        eventSubtitle=""
        eventLocation="Konkoly Observatory, Budapest, (Hungary)"
        eventUrl="https://events.konkoly.hu/RegionalLSSTWorkshop2025/"
        talkTitle="Hydrodynamic exploration of pulsating AGB stars: the scientific return of the regional LSST network"
        talkType="Contributed Talk"
        eventImagePath="/images/lsst-reg-budapest.jpg"
        talkPdfPath=""
        flexDir="row-reverse"
        >
        The terminal evolution of low- to intermediate-mass stars, the asymptotic giant branch (AGB), is marked by the onset of large-amplitude pulsation, which is both a crucial evolutionary ingredient as well as a valuable source of information for a variety of astrophysical applications. The 10-years Rubin-LSST survey will collect an unprecedented wealth of data for this kind of long-period variable (LPV) stars, the full exploitation of which requires accurate theoretical predictions. I will present the outcome of a significant effort underway aimed at the incremental construction of a wide grid of hydrodynamical pulsation models, best suited for describing LPV pulsation. The result from these calculations, coupled with synthetic models of resolved stellar populations, allowed us to reproduce the period-luminosity relations of pulsating AGBs in the Magellanic Clouds, and to describe the period-age relation of Miras and related fundamental-mode pulsators in star clusters, thereby providing solid theoretical grounds for employing LPVs as distance and age tracers. The most recent expansion of the model grids allowed us to ascertain the distinct nature between small-amplitude red giants and semi-regular variables (SRVs) in terms of the pulsation-driving mechanism, improving our understanding of the role of pulsation in the mass-loss process that terminates the evolution of these stars. This is a key step for an undergoing project aimed at characterizing the coexistence of pulsation with the binary-induced variability due to substellar companions, including former exoplanets. Currently, the grid of hydrodynamic models is undergoing a comprehensive expansion thanks to the computational resources made available by the University of Rijeka, as a result of a collaboration developed throughout the past LSST Regional Meetings. I will present the current status of this research, its planned outputs (including LPV pulsation parameters and synthetic lightcurve templates for Rubin-LSST), and the expected impact, in particular the characterization of pulsating carbon stars, of the SRV-Mira transition, and of the metallicity dependence of the LPV period-luminosity relation.
      </Talk>
    </AccordionPanel>
    <!--  -->
    <AccordionPanel
      aria-title="eas_2025_s9"
      handle="(2025)"
      title="Cork — EAS 2025 : Symposium 9">
      <Talk
        eventTitle="European Astronomical Society Annual Meeting"
        eventSubtitle="Symposium 9 : Stellar Ages Across the Cosmos"
        eventLocation="University College, Cork (Ireland)"
        eventUrl="https://eas.unige.ch/EAS2025/"
        talkTitle="The Mira period-age relation: potential for age determination and challenges"
        talkType="Contributed Talk"
        eventImagePath="/images/eas-cork-2025.jpg"
        talkPdfPath="/files/talk_trabucchi_cork_s9_2025.pdf"
        flexDir="row"
        >
        Evolved red giant stars display periodic variability as a result of stellar pulsation. Owing to their months- to years-long periods they are commonly known as Long-Period Variables (LPVs). They are usually evolving on the Asymptotic Giant Branch (AGB), and are associated with low- to intermediate-mass progenitors. Mira variables are an especially interesting subtype of LPVs: intrinsically very bright and with large photometric amplitudes of variability, they are easily detectable and identifiable even at relatively large distances, and represent promising distance and age indicators. The empirical notion that Miras originating from more massive progenitors tend to have longer periods than those from lower-mass stars (the “period-age relation”) is more than a century old and originates from kinematical studies of stars in the Solar neighborhood. In essence, stars with relatively large initial mass, and thus luminosity, evolve more rapidly to the Mira stage than smaller-mass stars, and have comparatively longer periods owing to the fact that Miras follow a period-luminosity relation. Despite the observational evidence, a rigorous theoretical framework has been lacking, partly due to the challenges in modeling Mira pulsations, in particular in terms of accurate period predictions. Indeed, most of the available prescriptions for linking periods with global stellar parameters come from linear pulsation models, which are inherently inadequate for modelling large-amplitude pulsation. To overcome this, we have adopted the results from hydrodynamic pulsation models, better suited for this purpose, and combined them with state-of-the-art stellar isochrone models. We obtained the first model-based description of the period-age relation of LPVs, in good agreement with observations of LPVs in clusters of known age. In this talk, I will discuss the main aspects of this study, its implications, and a number of recent applications of the theoretical period-age relation. An especially important aspect of this subject concerns the applicability of this method for dating stellar populations in different environments, in particular in terms of metallicity. Not only models indicate that the LPV instability strip is sensitive to chemical composition, but the very quantity adopted to classify Mira variables—the visual amplitude of variability—is determined by molecular formation and therefore depends on the metal abundances. Yet, there is no clear observational evidence that the period-luminosity and period-age relations are metal-dependent. Addressing this question requires both theoretical advancements and targeted observations. In this context, I will outline key next steps to establish the Mira period-age relation as a robust tool.
      </Talk>
    </AccordionPanel>
    <!--  -->
    <AccordionPanel
      aria-title="eas_2025_s1"
      handle="(2025)"
      title="Cork — EAS 2025 : Symposium 1">
      <Talk
        eventTitle="European Astronomical Society Annual Meeting"
        eventSubtitle="Symposium 1 : Gaia: The (TWO) Billion Star Galaxy Census"
        eventLocation="University College, Cork (Ireland)"
        eventUrl="https://eas.unige.ch/EAS2025/"
        talkTitle="Long-Period Variables light-curves processing and analysis: preparing for Gaia DR4"
        talkType="Contributed Talk"
        eventImagePath="/images/eas-cork-2025.jpg"
        talkPdfPath="/files/talk_trabucchi_cork_s1_2025.pdf"
        flexDir="row-reverse"
        >
        Stars born with low to intermediate mass (roughly 1 to 10 solar masses) eventually evolve into the Asymptotic Giant Branch (AGB) stage, during which they exhibit periodic light and radial velocity variability. This is attributed primarily to stellar pulsation in several low-order acoustic modes, which may be simultaneously active or alternate during the AGB. They result in photometric changes from a milli-magnitude level up to several magnitudes, radial velocity variations up to about 10 km/s, and periods ranging from a few days to several years, hence the name Long-Period Variables (LPVs). Additionally, they may display very long-term changes, dubbed “Long Secondary Periods” (LSPs), the interpretation of which is converging to a binary-induced modulation of the dust-enriched circumstellar environment. Since its second data release (DR2), Gaia has been a frontrunner for providing the astronomical community with high-quality, multi-epoch and multi-band photometric data for LPVs. The pioneering Gaia DR2 catalog of LPV candidates consisted of over 150’000 sources over the full sky and down to a limiting G-band amplitude of 0.2 mag based on 22-months long observations. This dataset has been greatly expanded with Gaia DR3, halving the amplitude threshold, increasing the number of sources to over 2.3 millions, and providing time series up to 34-months long. Additionally, the Gaia Focused Product Release delivered novel multi-epoch radial velocity data for almost 10’000 sources, with a 1-2 order-of-magnitude increase in sample size with respect to previously available data. These prelude to an upcoming Gaia DR4 version of the catalog that will be unprecedented both in size and quality. In preparation for it, we re-processed and re-analyzed the contents of the Gaia DR3/FPR sample, exploring the impact of alternative period-determination and time series-modeling methods, as well as the interoperability with data from other observational surveys. I will present the main results of this analysis, focusing on the application of multi-band periodogram techniques that include radial velocity information, the combination of Gaia and OGLE data, and their application to the characterization of LSPs. Long-term observations are critical for understanding the behavior of LPVs, to employ them for constraining stellar physics, and to fully exploit their potential as distance and age indicators. The outcome of our analysis highlights how Gaia represents an invaluable step in the construction of multi-decade time series, bridging past and ongoing surveys with the upcoming massive-scale, time-domain surveys (in particular the Legacy Survey of Space and Time, LSST), and enabling the community to maximize the extraction of accurate variability information from observational data.
      </Talk>
    </AccordionPanel>
    <!--  -->
    <AccordionPanel
      aria-title="lssteu6"
      handle="(2024)"
      title="La Palma — LSST@Europe 6">
      <Talk
        eventTitle="LSST@Europe 6"
        eventSubtitle=""
        eventLocation="La Palma, Canary Islands (Spain)"
        eventUrl="https://meetings.iac.es/LSSTEurope6/"
        talkTitle="Modeling long-period variability in evolved stars for Rubin-LSST"
        talkType="Contributed Talk"
        eventImagePath="/images/lsst-europe-6.jpg"
        talkPdfPath=""
        flexDir="row"
        >
        Low- to intermediate-mass stars evolve to the asymptotic giant branch (AGB) phase during which they display pulsation over months- to years-long time scales as long-period variables (LPVs). This process is crucial to understanding the late evolution and death of these stars, their stellar winds and the resulting pollution of the interstellar medium, as well as their compact remnants and the initial-final mass relation. Our knowledge of LPVs and related phenomena, as well as their astrophysical applications such as measuring stellar distances and ages, will benefit enormously from the LSST program thanks to its long planned duration. The full exploitation of such observations requires solid theoretical grounds. During this talk I will cover a number of recent developments in our work involving the modeling of pulsation in evolved stars and the simulation of variability properties of populations of LPVs, part of our in-kind contribution to Rubin-LSST. I will also discuss a number of parallel projects, related to this topic, that are being carried out among our group and are expected to be of interest for the Rubin community.
      </Talk>
    </AccordionPanel>
    <!--  -->
    <AccordionPanel
      aria-title="eas_2024"
      handle="(2024)"
      title="Padova — EAS 2024">
      <Talk
        eventTitle="European Astronomical Society Annual Meeting"
        eventSubtitle="Gaia: The (TWO) Billion Star Galaxy Census: from the Solar System to our Milky Way and beyond"
        eventLocation="Centro Congressi PadovaFiere, Padova (Italy)"
        eventUrl="https://eas.unige.ch/EAS2024/session.jsp?id=S4"
        talkTitle="The Gaia Focused Product Release Catalog of Long-Period Variable candidates"
        talkType="Contributed Talk"
        eventImagePath="/images/eas-padova-2024.jpg"
        talkPdfPath="/files/talk_trabucchi_padova2024.pdf"
        flexDir="row-reverse"
        >
        Long-period variables (LPVs) represent the late evolutionary stages of low- to intermediate-mass stars (on the Asymptotic Giant Branch, AGB) or massive stars (Red Supergiants, RSGs). They display periodic variability attributed primarily to stellar pulsation in several low-order modes, possibly at the same time. They also exhibit long-term periodic changes, dubbed “long secondary periods” (LSPs), whose nature is still unclear. Understanding these variability processes is crucial to study the evolution of these stars and the mass-loss process that leads to their death, as well as to the enrichment of the interstellar medium by their nucleosynthesis products. In 2016, the second Gaia Data Release (Gaia DR2) delivered photometric time series for over 150'000 LPV candidates based on 22 months of observations. With Gaia DR3 (2022), this number increased to more than 2.3 millions, extending the span of the time series up to 34 months. Among them, 10’000 sources brighter than G=14mag were selected and published with their radial velocity time series as part of the Gaia Focused Product Release (FPR) of October 2023. While measuring the mean radial velocity of a star is a key ingredient to understanding the dynamics of the Galaxy's stellar content, Gaia's multi-epoch observations allow us to monitor radial velocity variability - in parallel to photometric variability. I will present the purpose, construction and content of the FPR catalog of LPVs, focusing on the potential provided by the combination of epoch photometry and radial velocity data distinguishing between different types of variability such as pulsation, LSPs, and ellipsoidal variations. The LPV catalogue published in the FPR is an appealing teaser for what is expected for DR4. It has already substantially expanded the availability of epoch radial velocity data for long-period variables, and is of unprecedented value for investigating the variability of evolved red giants.
      </Talk>
    </AccordionPanel>
    <!--  -->
    <AccordionPanel
      aria-title="seminar_heidelberg"
      handle="(2024)"
      title="[Virtual] — Seminar @ MPA Stellar Group">
      <Talk
        eventTitle="Invited Seminar"
        eventSubtitle="Max-Planck-Institut für Astronomie"
        eventLocation="Heidelberg (Germany)"
        eventUrl=""
        talkTitle="Long-Period Variables: Recent Developments in the Modelling and Interpretation"
        talkType=""
        eventImagePath="/images/talk-bg.jpg"
        talkPdfPath="/files/seminar_trabucchi_heidelberg2024.pdf"
        flexDir="row"
        >
        During their late evolution, low-/intermediate-mass stars become very luminous, mass-losing, pulsating red giants called "long-period variables". Characterizing their pulsation physics is crucial to understand their evolution and impact on the circumstellar environment, as well as to exploit their potential as distance and age indicators. I will present an overview of the main results in this context achieved by our research group in recent years, their impact on our understanding of the observed properties of these stars, and the next development planned for the future.
      </Talk>
    </AccordionPanel>
    <!--  -->
    <AccordionPanel
      aria-title="lssteu5"
      handle="(2023)"
      title="Poreč — LSST@Europe 5">
      <Talk
        eventTitle="LSST@Europe 5"
        eventSubtitle="Towards LSST science, together!"
        eventLocation="Poreč (Croatia)"
        eventUrl="https://www.lssteu5.eu/"
        talkTitle="Simulating the pulsation of long-period variables for LSST"
        talkType="Contributed Talk"
        eventImagePath="/images/lsst-europe-5-logo.jpg"
        talkPdfPath="/files/talk_trabucchi_porec2023.pdf"
        flexDir="row-reverse"
        >
        Long-period variables (LPVs) represent the final stages in the evolution of low- and intermediate-mass stars. As they evolve on the Asymptotic Giant Branch (AGB) they become unstable to pulsation in multiple modes, with periods of orders of months up to years, and amplitudes from a milli-magnitude level up to several magnitudes in visual bands. With its high cadence and multi-year observational baseline, LSST is expected to provide exceptional data to study these stars and to exploit their potential for several applications of high astrophysical interest, including distance measurements and age estimates, constraining stellar evolution models, and investigating stellar mass-loss and the chemical evolution of galaxies. Such studies will have to rely on solid theoretical grounds in terms of the description of stellar pulsation in red giant stars, and its connection with stellar structure and evolution. I report on the ongoing effort to compute an updated grid of 1D hydrodynamic models to accurately describe the pulsation of the envelope of evolved stars, with the purpose of enabling the continuous analysis of LPVs observed by LSST throughout the survey. The new grid will fully cover the space of AGB stellar parameters with special attention to chemical composition, so to be able to describe both O-rich and C-rich chemical types, as well as multiple astrophysical environments with different metallicities (the Galactic halo, disk and bulge, dwarf galaxies, and so on). The models will allow for the derivation of an accurate connection between variability observables (multiple pulsation periods) and underlying physical properties (mass, radius, metallicity). The grid will also give access to optimized template light curves and cycle variations of relevant physical quantities, enabling a detailed characterization of LSST observations as well as a deeper understanding of the physics of evolved stars.
      </Talk>
    </AccordionPanel>
    <!--  -->
    <AccordionPanel
      aria-title="30_cu7"
      handle="(2023)"
      title="Napoli — 30th Gaia DPAC CU7 Meeting">
      <Talk
        eventTitle="30th Meeting of the Gaia DPAC Coordination Unit 7"
        eventSubtitle=""
        eventLocation="INAF - Osservatorio Astronomico di Capodimonte, Napoli (Italy)"
        eventUrl="https://sites.google.com/inaf.it/cu7-meeting-n-30/home"
        talkTitle="Focused Product Release: Radial Velocities Time Series of Long-Period Variables"
        talkType="Invited Report"
        eventImagePath="/images/oacn.jpg"
        talkPdfPath=""
        flexDir="row"
        >
      </Talk>
    </AccordionPanel>
    <!--  -->
    <AccordionPanel
      aria-title="iaus376"
      handle="(2023)"
      title="[Virtual] — IAU Symposium 376">
      <Talk
        eventTitle="International Astronomical Union Symposium 376"
        eventSubtitle="At the cross-roads of astrophysics and cosmology: Period-luminosity relations in the 2020s"
        eventLocation="Budapest (Hungary)"
        eventUrl="https://iaus376.org/"
        talkTitle="Long-Period Variables as Distance and Age Indicators in the Era of Gaia and LSST"
        talkType="Invited Talk"
        eventImagePath="/images/iaus-376.jpg"
        talkPdfPath="/files/talk_trabucchi_budapest2023.pdf"
        flexDir="row-reverse"
        >
        Low- and intermediate-mass stars terminate their evolution on the Asymptotic Giant Branch (AGB) as Long-Period Variables (LPVs): bright red giants pulsating on timescales between about a month and a few years. Their variability is known as a powerful diagnostic for constraining stellar physics (most importantly dust formation and mass loss, key to galaxy evolution) and estimating elusive stellar properties (masses, radii, …). LPVs obey period-age and period-luminosity relations enabling their use as distance indicators and for mapping young- and intermediate-age stellar populations. Miras, a class of highly luminous LPVs characterized by large visual amplitudes, are especially promising for reaching further distances than those accessible to Classical Cepheids. In this talk I will provide an overview of our recent research in this active field, with focus on two main subjects. I will discuss the current status and prospects of the theoretical machinery developed by the Padova stellar research group. This highly integrated framework of evolutionary tracks, pulsation models, and stellar population synthesis tools was crucial to attain a self-consistent interpretation of the global properties of LPVs observed by OGLE and Gaia in the Magellanic Clouds, and will be foundational to analyze the massive amount of data from upcoming large-scale variability surveys such as Rubin-LSST. At the same time, the understanding obtained from these models is instrumental for the extraction of a substantial wealth of information still buried in existing observational catalogs. This is especially true for the Semi-Regular Variables (SRVs), the somewhat neglected progenitors of Miras, that have the potential to complement the latter as distance indicators. Compared to Miras, SRVs are more numerous in any given stellar population, follow the same period-luminosity relation as well as an additional one and suffer from shallower circumstellar extinction. Moreover, they are found in older stellar populations, often probed with RR Lyrae variables, compared to which the SRVs are substantially brighter. These arguments motivated a project aimed at assessing their potential as standard candles, the results of which I will present in the second part of this talk.
      </Talk>
    </AccordionPanel>
    <!--  -->
    <AccordionPanel
      aria-title="dpac_6"
      handle="(2023)"
      title="[Virtual] — Gaia DPAC 2023">
      <Talk
        eventTitle="6th Meeting of the Gaia Data Processing and Analysis Consortium"
        eventSubtitle=""
        eventLocation="Neue Universität, Heidelberg (Germany)"
        eventUrl="https://zah.uni-heidelberg.de/talks-seminars-events/gaia-dpac-2021-153-1932021"
        talkTitle="Gaia Focused Product Release - Epoch Radial Velocities for Long-Period Variables"
        talkType="Invited Report"
        eventImagePath="/images/dpac-2023.jpg"
        talkPdfPath=""
        flexDir="row"
        >
      </Talk>
    </AccordionPanel>
    <!--  -->
    <AccordionPanel
      aria-title="lssteu4"
      handle="(2022)"
      title="Roma — LSST@Europe 4">
      <Talk
        eventTitle="LSST@Europe 4"
        eventSubtitle="Shaping the European Contribution to LSST"
        eventLocation="Accademia dei Lincei, Roma (Italy)"
        eventUrl="https://sites.google.com/inaf.it/lssteurope4"
        talkTitle="Simulating Miras & Long-Period Variables in LSST"
        talkType="Contributed Talk"
        eventImagePath="/images/lsst-europe-4-logo.jpg"
        talkPdfPath="/files/talk_trabucchi_roma2022.pdf"
        flexDir="row-reverse"
        >
        Long-period variables (LPVs) are pulsating stars approaching the tip of the red giant branch or the end of their evolution on the asymptotic giant branch (AGB). They obey one ore more period-luminosity relations and can reach high intrinsic luminosities, which make them promising distance indicators. Moreover, they have distinctively red colors and can reach very large photometric amplitudes of variability in the Mira-like phase, thus being easily detectable and identifiable. Pulsation in the AGB is a crucial part in the processes of mass-loss, dust formation and the enrichment of the interstellar medium, and is a powerful diagnostic to constrain global stellar parameters and improve stellar evolutionary models. I will present the results of recent pulsation models of LPVs, that will be implemented in the simulations of the LSST stellar content.
      </Talk>
    </AccordionPanel>
    <!--  -->
    <AccordionPanel
      aria-title="lsst_regional_2"
      handle="(2022)"
      title="Plitviče — The 2nd LSST Regional Workshop">
      <Talk
        eventTitle="The 2nd LSST Regional Workshop"
        eventSubtitle=""
        eventLocation="Plitviče (Croatia)"
        eventUrl="http://faculty.washington.edu/ivezic/lsst/LOI2022Plitvice/"
        talkTitle="Long-Period Variables as Distance and Age Indicators"
        talkType="Contributed Talk"
        eventImagePath="/images/plitvice.jpg"
        talkPdfPath=""
        flexDir="row"
        >
        The end-point of stellar evolution on the Asymptotic Giant Branch (AGB) is represented by Mira variables, large-amplitude fundamental-mode pulsators whose NIR period-luminosity relation (PLR) is a promising standard candle. Semi-regular variables (SRVs), the direct progenitors of Miras, are traditionally considered as a distinct variability type than Miras, and rarely considered as potential distance indicators. A systematic analysis of OGLE-III data for Miras and SRVs in the Magellanic Clouds shows that SRVs can actually be very similar to Miras, and that a revision of the traditional distinction between the two could lead to considerable benefits in terms of the performance of their PLR as a distance indicator. Because of this relation, such stars can also be used as age indicators. This has been known for several decades because of the relation between their periods and average kinematics, which connect longer-period Miras with younger stellar populations. Using a new prescription I derived from hydrodynamic models for accurately computing the pulsation periods of Miras as a function of physical parameters, I present the first theory-based analysis of the period-age relation of LPVs, and discuss its implications.
      </Talk>
    </AccordionPanel>
    <!--  -->
    <AccordionPanel
      aria-title="delve"
      handle="(2021)"
      title="[Virtual] — DELVE">
      <Talk
        eventTitle="DELVE: The Death-Throes of Evolved Stars"
        eventSubtitle="A Virtual Encounter"
        eventLocation="KU Leuven Institute of Astronomy (Belgium)"
        eventUrl="https://fys.kuleuven.be/ster/events/conferences/2021/delve"
        talkTitle="Advancements in the Modelling and Interpretation of Long-Period Variables"
        talkType="Contributed Talk"
        eventImagePath="/images/delve.jpg"
        talkPdfPath="/files/talk_trabucchi_delve2021.pdf"
        flexDir="row-reverse"
        >
        AGB stars display long-period variability (of order of hundreds of days) due to stellar pulsation, which is crucial in the mass-loss process that leads to the death of these stars. It is also a valuable investigation tool as, once backed by accurate models, it provides a way to estimate global stellar parameters. Moreover, AGB stars follow several distinct period-luminosity relations, and being intrinsically bright have thus the potential of being powerful distance indicators. The frequent multi-periodic nature of long-period variables adds a degree of complexity to their observed light curves that often makes their analysis more difficult, but at the same time carries additional physical information on their nature. In this talk I will present the most recent results concerning the nonlinear modelling of pulsation in AGB stars, and the first accurate prescription for the fundamental mode pulsation of Miras and related long-period variables, in agreement with observations of evolved red giants in the Magellanic Clouds. I will also present the preliminary results of the ongoing efforts to analyze multi-periodicity in long-period variables and apply it to the characterization of evolved stellar populations and their use as standard candles.
      </Talk>
    </AccordionPanel>
    <!--  -->
    <AccordionPanel
      aria-title="brite_2019"
      handle="(2019)"
      title="Wien — Stars and their Variability Observed from Space">
      <Talk
        eventTitle="Stars and their Variability Observed from Space"
        eventSubtitle="Celebrating the Birthday of BRITE-Constellation"
        eventLocation="Universität Wien (Austria)"
        eventUrl="https://starsandspace.univie.ac.at/home/"
        talkTitle="Modelling Long-Period Variables in the Gaia Era"
        talkType="Contributed Talk"
        eventImagePath="/images/brite-2019.jpg"
        talkPdfPath="/files/talk_trabucchi_wien2019.pdf"
        flexDir="row"
        >
        Long-period variables (LPVs) are asymptotic giant branch (AGB) and upper red giant branch (RGB) stars that exhibit variability due to stellar oscillations in one or more modes of low radial order. Owing to the strong link between pulsation and stellar properties, their observed periods and amplitudes provide a powerful tool to estimate stellar masses and radii. Being deeply entwined with highly uncertain processes such as convection, mass-loss, and dust-formation, the variability of these evolved stars represents a promising channel to better understand stellar physics. Finally, LPVs follow several distinct period-luminosity relations that hold a high potential as distance indicators. Large-scale microlensing surveys (EROS, MACHO, OGLE) carried on during the last few decades turned the Magellanic Clouds into ideal laboratories to study the ensemble properties of LPVs. Today, the Gaia mission is providing new insight into these objects, as well as new possibilities to apply them to the characterization of stellar populations. I will present here some of these recent results, as well as a novel approach to their interpretation based on the combination of new pulsation models with state-of-the-art synthetic stellar population models. I will cover the main shortcomings of the theory that are becoming evident from the emerging picture of LPVs in the Magellanic Clouds, as well as the constraints offered by variability observations to improve theoretical models.
      </Talk>
    </AccordionPanel>
    <!--  -->
    <AccordionPanel
      aria-title="iauga_30"
      handle="(2018)"
      title="Wien — IAU Symposium 343">
      <Talk
        eventTitle="30th General Assembly of the International Astronomical Union"
        eventSubtitle="Symposium 343 – Why Galaxies Care About AGB Stars - A Continuing Challenge Through Cosmic Time"
        eventLocation="Austria Center, Wien (Austria)"
        eventUrl="https://astronomy2018.univie.ac.at/symposia/symposium343/index.htm"
        talkTitle="Characterization of Long-Period Variables in the Magellanic Clouds"
        talkType="Contributed Talk"
        eventImagePath="/images/iauga-30.jpg"
        talkPdfPath=""
        flexDir="row"
        >
        Asymptotic Giant Branch (AGB) stars often exhibit pulsation in modes of low radial order and periods between a few days and a few thousand days. The observed periods and variability amplitudes of such Long-Period Variables (LVPs) provide an additional constraint to be matched by stellar evolution and population models, as well as a powerful tool to infer stellar parameters. LPVs are known to follow several well defined period-luminosity (PL) relations at infrared wavelengths, representing promising distance indicators, especially in the case of the bright, large-amplitude Mira variables. In order to fully exploit the potential of LPVs in the study of stellar evolution and stellar populations, it is necessary to understand and characterise their observed variability features, both in relation to their photometric properties and the predictions from evolutionary and pulsation models. Of crucial importance is the correct identification of the actual pulsation modes involved in the observed PL sequences, a long debated topic. We present here a characterisation of the population of LPVs in the Magellanic Clouds. To do so, we make use of a large and improved grid of pulsation models, computed including updated opacity data for the specific composition of O- and C-rich stars. Pulsation models are combined with a population synthesis tool to simulate a population of evolved red giant variables. Models are compared with observational data from the OGLE-III Catalogue of Variable Stars, allowing us to provide a consistent interpretation of the observed PL sequences. We discuss some of the possibilities related to the use of pulsation models and observed pulsation properties to assist the calibration of stellar evolutionary models. Some of the issues involved in the theoretical modelling of pulsation in evolved red giants are also discussed.
      </Talk>
    </AccordionPanel>
    <!--  -->
    <AccordionPanel
      aria-title="seminar_geneve"
      handle="(2018)"
      title="Genève — Seminar @ Observatoire Astronomique">
      <Talk
        eventTitle="Invited Seminar"
        eventSubtitle="Astronomical Observatory - Department of Astronomy, Geneva University"
        eventLocation="Genève (Switzerland)"
        eventUrl=""
        talkTitle="New Pulsation Models of AGB Stars - Exploiting the Potential of Long-Period Variables"
        talkType=""
        eventImagePath="/images/talk-bg.jpg"
        talkPdfPath=""
        flexDir="row-reverse"
        >
      </Talk>
    </AccordionPanel>
    <!--  -->
    <AccordionPanel
      aria-title="lssteu3"
      handle="(2018)"
      title="Lyon — LSST@Europe 3">
      <Talk
        eventTitle="LSST@Europe 3"
        eventSubtitle="Large Synoptic Survey Telescope - Building Science Collaborations"
        eventLocation="Maison Internationale des Langues et des Cultures, Lyon (France)"
        eventUrl="https://indico.in2p3.fr/event/16341/"
        talkTitle="Long-Period Variables as Seen by LSST"
        talkType="Contributed Talk"
        eventImagePath="/images/lsst-europe-3.jpg"
        talkPdfPath="/files/talk_trabucchi_lyon2018.pdf"
        flexDir="row"
        >
      </Talk>
    </AccordionPanel>
    <!--  -->
    <AccordionPanel
      aria-title="beijing_2017"
      handle="(2017)"
      title="Beijing — Stellar Populations and the Distance Scale">
      <Talk
        eventTitle="Stellar Populations and the Distance Scale"
        eventSubtitle="A Conference in Honour of Jeremy Mould"
        eventLocation="Kavli Institute for Astronomy and Astrophysics, Peking University, Beijing (China)"
        eventUrl="http://kiaa.pku.edu.cn/info/1026/5177.htm"
        talkTitle="Characterization of Long-Period Variables in the Magellanic Clouds"
        talkType="Contributed Talk"
        eventImagePath="/images/beijing-2017.jpg"
        talkPdfPath="/files/talk_trabucchi_beijing2017.pdf"
        flexDir="row-reverse"
        >
      </Talk>
    </AccordionPanel>
  </div>
</template>
<!-- ####################################################################### -->
<style scoped>
  .link {
    text-decoration: underline;
    text-decoration-style: dotted;
    color: inherit;
  }
  .title {
    padding: 30px 0 0 0;
    font-size: 32pt;
    font-family: 'Ubuntu';
    font-style: normal;
    font-weight: 400;
    color: #df7366;
    margin-bottom: 30px;
  }
  .content {
    padding: 0 0 30px 0;
    width: 100%;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    font-size: 16pt;
    font-family: 'Ubuntu';
    font-style: normal;
    font-weight: 300;
    color: #414141;
    line-height: 2;
    text-align: center;
  }
  .section-box {
    padding: 80px 10dvw;
    width: 100dvw;
    min-height: 100dvh;
    background-color: v-bind(bgcolor);
    display: flex;
    flex-direction: column;
    justify-content: flex-start;
    align-items: center;
  }
  @media (max-width: 1279px) {
    .section-box {
      width: 100%;
      min-height: 0;
      padding: 48px 16px;
    }
    .title {
      font-family: Ubuntu, sans-serif;
      padding: 0;
      font-size: 1.75rem;
      text-align: center;
      margin-bottom: 20px;
    }
    .content {
      font-family: Ubuntu, sans-serif;
      max-width: 75ch;
      font-size: 1rem;
      line-height: 1.6;
    }
  }
</style>
