<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover">
    <title>Cloud & Defensive Security Architect | Profile</title>
    <!-- Google Fonts & simple reset for clean professional look -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:opsz,wght@14..32,300;14..32,400;14..32,500;14..32,600;14..32,700&display=swap" rel="stylesheet">
    <!-- Font Awesome 6 (free icons) for authenticity & security badges -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            background: #f0f4f8;
            font-family: 'Inter', system-ui, -apple-system, 'Segoe UI', Roboto, sans-serif;
            line-height: 1.5;
            color: #1a2c3e;
            padding: 2rem 1.5rem;
        }

        /* main container – responsive, max-width for large screens */
        .profile-container {
            max-width: 1280px;
            margin: 0 auto;
            background: #ffffff;
            border-radius: 32px;
            box-shadow: 0 20px 35px -12px rgba(0, 0, 0, 0.08), 0 1px 3px rgba(0, 0, 0, 0.02);
            overflow: hidden;
            transition: all 0.2s ease;
        }

        /* header area with subtle gradient & brand */
        .hero-section {
            background: linear-gradient(135deg, #0B2A3B 0%, #123e52 100%);
            padding: 2.5rem 2.5rem 2rem 2.5rem;
            color: white;
        }

        .badge-row {
            display: flex;
            flex-wrap: wrap;
            gap: 0.75rem;
            margin-bottom: 1.75rem;
        }

        .pro-badge {
            background: rgba(255,255,255,0.15);
            backdrop-filter: blur(4px);
            padding: 0.3rem 1rem;
            border-radius: 40px;
            font-size: 0.8rem;
            font-weight: 500;
            letter-spacing: 0.3px;
            display: inline-flex;
            align-items: center;
            gap: 8px;
        }

        .pro-badge i {
            font-size: 0.85rem;
        }

        .identity {
            display: flex;
            flex-wrap: wrap;
            justify-content: space-between;
            align-items: flex-end;
            gap: 1.5rem;
        }

        .title-area h1 {
            font-size: 2.5rem;
            font-weight: 700;
            letter-spacing: -0.02em;
            margin-bottom: 0.4rem;
        }

        .title-area .role {
            font-size: 1.2rem;
            font-weight: 500;
            opacity: 0.9;
            display: flex;
            align-items: center;
            gap: 8px;
            flex-wrap: wrap;
        }

        .title-area .role i {
            font-size: 1.1rem;
        }

        .contact-links {
            display: flex;
            gap: 1.2rem;
            flex-wrap: wrap;
            background: rgba(255,255,255,0.08);
            padding: 0.7rem 1.3rem;
            border-radius: 60px;
        }

        .contact-links a {
            color: white;
            text-decoration: none;
            font-size: 0.9rem;
            font-weight: 500;
            display: inline-flex;
            align-items: center;
            gap: 8px;
            transition: opacity 0.2s;
        }

        .contact-links a:hover {
            opacity: 0.8;
        }

        /* main content grid */
        .content-grid {
            display: grid;
            grid-template-columns: 1fr 0.9fr;
            gap: 2rem;
            padding: 2.5rem;
        }

        /* left column */
        .about-section, .cert-section, .core-expertise {
            margin-bottom: 2rem;
        }

        .section-title {
            font-size: 1.25rem;
            font-weight: 600;
            color: #0B2A3B;
            border-left: 4px solid #2c7da0;
            padding-left: 0.9rem;
            margin-bottom: 1.2rem;
            display: flex;
            align-items: center;
            gap: 0.6rem;
        }

        .section-title i {
            color: #2c7da0;
            font-size: 1.25rem;
        }

        .about-text {
            color: #2c3e4e;
            font-size: 0.95rem;
            margin-bottom: 1rem;
            line-height: 1.6;
        }

        .skill-tags {
            display: flex;
            flex-wrap: wrap;
            gap: 10px;
            margin-top: 0.8rem;
        }

        .skill-tag {
            background: #eef2f5;
            padding: 0.3rem 1rem;
            border-radius: 40px;
            font-size: 0.8rem;
            font-weight: 500;
            color: #1f5068;
            transition: all 0.2s;
        }

        .skill-tag i {
            margin-right: 6px;
            font-size: 0.75rem;
        }

        .cert-list {
            display: flex;
            flex-direction: column;
            gap: 0.8rem;
        }

        .cert-item {
            display: flex;
            align-items: baseline;
            gap: 12px;
            font-size: 0.9rem;
        }

        .cert-item i {
            width: 24px;
            color: #1f7b4d;
            font-size: 1.1rem;
        }

        .cert-item span {
            font-weight: 500;
            color: #1f3b4a;
        }

        .badge-mini {
            background: #e9ecef;
            padding: 0.2rem 0.6rem;
            border-radius: 20px;
            font-size: 0.7rem;
            font-weight: 600;
            margin-left: 8px;
            color: #2c7da0;
        }

        /* expertise cards */
        .expertise-grid {
            display: flex;
            flex-direction: column;
            gap: 1rem;
        }

        .exp-card {
            background: #fafcff;
            border-radius: 20px;
            padding: 1rem 1.2rem;
            border: 1px solid #e2edf2;
            transition: all 0.2s;
        }

        .exp-card:hover {
            border-color: #cbdde6;
            background: white;
            box-shadow: 0 6px 12px -10px rgba(0,0,0,0.05);
        }

        .exp-title {
            font-weight: 700;
            font-size: 1rem;
            margin-bottom: 0.5rem;
            display: flex;
            align-items: center;
            gap: 0.5rem;
        }

        .exp-title i {
            color: #2c7da0;
            width: 24px;
        }

        .exp-desc {
            font-size: 0.85rem;
            color: #3a5a6e;
            margin-left: 32px;
        }

        /* right column: cloud security focus & metrics, defensive strategies */
        .stat-card, .framework-box {
            background: #f8fafd;
            border-radius: 24px;
            padding: 1.4rem;
            margin-bottom: 1.8rem;
            border: 1px solid #e4edf2;
        }

        .stat-header {
            font-weight: 700;
            font-size: 1.1rem;
            display: flex;
            align-items: center;
            gap: 10px;
            margin-bottom: 1rem;
            color: #0a2a38;
        }

        .stat-list {
            list-style: none;
        }

        .stat-list li {
            margin-bottom: 0.8rem;
            display: flex;
            align-items: center;
            gap: 12px;
            font-size: 0.9rem;
        }

        .stat-list i.fa-shield-haltered, .stat-list i.fa-cloud {
            width: 26px;
            color: #2c7da0;
        }

        .progress-container {
            margin-top: 0.5rem;
        }

        .progress-label {
            display: flex;
            justify-content: space-between;
            font-size: 0.75rem;
            font-weight: 500;
            margin-bottom: 4px;
        }

        .progress-bar-bg {
            background: #e2e8f0;
            border-radius: 16px;
            height: 6px;
            overflow: hidden;
        }

        .progress-fill {
            background: #2c7da0;
            width: 0%;
            height: 100%;
            border-radius: 16px;
        }

        .pill-group {
            display: flex;
            flex-wrap: wrap;
            gap: 8px;
            margin-top: 12px;
        }

        .pill {
            background: white;
            border: 1px solid #cbdde6;
            border-radius: 40px;
            padding: 0.25rem 0.9rem;
            font-size: 0.75rem;
            font-weight: 500;
            color: #1a5068;
        }

        hr {
            margin: 1rem 0;
            border: none;
            border-top: 1px solid #e0ecf2;
        }

        /* footer */
        .footer-note {
            background: #f8fafc;
            border-top: 1px solid #e4edf2;
            padding: 1.2rem 2.5rem;
            text-align: center;
            font-size: 0.8rem;
            color: #5b7f92;
            display: flex;
            justify-content: space-between;
            flex-wrap: wrap;
            gap: 0.8rem;
        }

        .status-badge {
            display: inline-flex;
            align-items: center;
            gap: 6px;
            background: #e9f4e9;
            color: #1f6e43;
            padding: 0.2rem 0.8rem;
            border-radius: 40px;
            font-size: 0.75rem;
            font-weight: 500;
        }

        @media (max-width: 860px) {
            .content-grid {
                grid-template-columns: 1fr;
                gap: 1.5rem;
                padding: 1.8rem;
            }
            .hero-section {
                padding: 1.8rem;
            }
            .identity {
                flex-direction: column;
                align-items: flex-start;
            }
            .title-area h1 {
                font-size: 2rem;
            }
            .contact-links {
                padding: 0.6rem 1rem;
            }
            .footer-note {
                flex-direction: column;
                text-align: center;
                padding: 1rem 1.5rem;
            }
        }

        @media (max-width: 480px) {
            body {
                padding: 1rem;
            }
            .skill-tag {
                font-size: 0.7rem;
            }
            .exp-title {
                font-size: 0.9rem;
            }
        }

        /* custom glint for professional feel */
        a {
            text-decoration: none;
        }

        .glow-text {
            background: linear-gradient(120deg, #e0f0f7, #ffffff);
        }

        .shadow-sm {
            box-shadow: 0 2px 6px rgba(0, 0, 0, 0.02);
        }
    </style>
</head>
<body>
<div class="profile-container">
    <!-- HERO header: Defensive & Cloud Security Identity -->
    <div class="hero-section">
        <div class="badge-row">
            <div class="pro-badge"><i class="fas fa-shield-alt"></i> Defensive Security Lead</div>
            <div class="pro-badge"><i class="fas fa-cloud-upload-alt"></i> Cloud Security Architect</div>
            <div class="pro-badge"><i class="fas fa-lock"></i> Zero Trust Practitioner</div>
            <div class="pro-badge"><i class="fas fa-certificate"></i> CISSP · CCSK · AWS Security Specialty</div>
        </div>
        <div class="identity">
            <div class="title-area">
                <h1>Alex M. Sterling</h1>
                <div class="role">
                    <i class="fas fa-briefcase"></i> Senior Defensive Cloud Security Expert
                    <span style="font-size:0.8rem; background: rgba(255,255,255,0.2); padding: 0.2rem 0.7rem; border-radius: 20px;">SecOps & IR</span>
                </div>
                <div style="font-size:0.85rem; margin-top: 0.6rem; opacity:0.85;">
                    <i class="fas fa-map-marker-alt"></i> Austin, TX · Global Remote
                </div>
            </div>
            <div class="contact-links">
                <a href="#"><i class="fab fa-github"></i> github/cloud-defend-pro</a>
                <a href="#"><i class="fab fa-linkedin"></i> linkedin/in/alex-sterling</a>
                <a href="#"><i class="fas fa-envelope"></i> a.sterling@defsec.cloud</a>
            </div>
        </div>
    </div>

    <!-- main grid: left (bio, core skills, certs) + right (cloud def metrics / frameworks) -->
    <div class="content-grid">
        <!-- LEFT COLUMN -->
        <div>
            <div class="about-section">
                <div class="section-title">
                    <i class="fas fa-user-shield"></i> <span>About Me</span>
                </div>
                <div class="about-text">
                    Seasoned cybersecurity engineer with 12+ years of experience architecting resilient cloud defenses, 
                    threat detection pipelines, and incident response strategies across AWS, Azure, and GCP. I specialize 
                    in proactive defense — from securing critical workloads to building automated security guardrails. 
                    Passionate about adversary emulation, cloud-native detection engineering, and bridging DevSecOps 
                    with compliance frameworks (SOC2, ISO27001, PCI-DSS).
                </div>
                <div class="skill-tags">
                    <span class="skill-tag"><i class="fas fa-shield-virus"></i> Threat Hunting</span>
                    <span class="skill-tag"><i class="fas fa-fire-extinguisher"></i> Incident Response</span>
                    <span class="skill-tag"><i class="fas fa-network-wired"></i> AWS WAF / Shield</span>
                    <span class="skill-tag"><i class="fas fa-code-branch"></i> Terraform Security</span>
                    <span class="skill-tag"><i class="fas fa-chart-line"></i> SIEM (Splunk / Sentinel)</span>
                    <span class="skill-tag"><i class="fas fa-key"></i> CSPM / CWPP</span>
                </div>
            </div>

            <div class="cert-section">
                <div class="section-title">
                    <i class="fas fa-award"></i> <span>Key Credentials</span>
                </div>
                <div class="cert-list">
                    <div class="cert-item"><i class="fas fa-certificate"></i><span>CISSP</span> <span class="badge-mini">(ISC)²</span></div>
                    <div class="cert-item"><i class="fas fa-cloud"></i><span>CCSK v4</span> <span class="badge-mini">CSA</span></div>
                    <div class="cert-item"><i class="fab fa-aws"></i><span>AWS Certified Security – Specialty</span> <span class="badge-mini">SCS-C02</span></div>
                    <div class="cert-item"><i class="fab fa-microsoft"></i><span>Azure Security Engineer Associate</span> <span class="badge-mini">AZ-500</span></div>
                    <div class="cert-item"><i class="fas fa-fingerprint"></i><span>Certified Cloud Security Professional (CCSP)</span> <span class="badge-mini">in progress</span></div>
                </div>
            </div>

            <div class="core-expertise">
                <div class="section-title">
                    <i class="fas fa-microchip"></i> <span>Defensive Focus Areas</span>
                </div>
                <div class="expertise-grid">
                    <div class="exp-card">
                        <div class="exp-title"><i class="fas fa-eye"></i> Cloud Detection & Response</div>
                        <div class="exp-desc">Real-time anomaly detection · GuardDuty & Microsoft Defender for Cloud · custom sigma rules.</div>
                    </div>
                    <div class="exp-card">
                        <div class="exp-title"><i class="fas fa-database"></i> Data Security Posture</div>
                        <div class="exp-desc">Data loss prevention, encryption at rest/in-transit, secrets management & RBAC hardening.</div>
                    </div>
                    <div class="exp-card">
                        <div class="exp-title"><i class="fas fa-infinity"></i> Secure CI/CD Pipelines</div>
                        <div class="exp-desc">Shift-left security · SAST/DAST integration · infrastructure as code scanning (checkov, tfsec).</div>
                    </div>
                </div>
            </div>
        </div>

        <!-- RIGHT COLUMN : cloud defense metrics, frameworks & authentication style -->
        <div>
            <div class="stat-card">
                <div class="stat-header">
                    <i class="fas fa-chart-simple"></i> Cloud Defense Maturity
                </div>
                <ul class="stat-list">
                    <li><i class="fas fa-shield-haltered"></i> <span><strong>Threat Coverage</strong> — 98% cloud asset coverage</span>
                        <div class="progress-container">
                            <div class="progress-label"><span>Logging & Monitoring</span><span>98%</span></div>
                            <div class="progress-bar-bg"><div class="progress-fill" style="width:98%"></div></div>
                        </div>
                    </li>
                    <li><i class="fas fa-cloud-arrow-up"></i> <span><strong>Security posture (CSPM)</strong> — 94% compliance score</span>
                        <div class="progress-container">
                            <div class="progress-label"><span>Misconfiguration remediation</span><span>94%</span></div>
                            <div class="progress-bar-bg"><div class="progress-fill" style="width:94%"></div></div>
                        </div>
                    </li>
                    <li><i class="fas fa-clock"></i> <span><strong>MTTD / MTTR</strong> — 4 min / 28 min (cloud incidents)</span>
                        <div class="progress-container mt-1">
                            <div class="progress-label"><span>Mean time to detect</span><span>optimized</span></div>
                        </div>
                    </li>
                </ul>
            </div>

            <div class="framework-box">
                <div class="stat-header">
                    <i class="fas fa-cubes"></i> Security Framework Integration
                </div>
                <div class="pill-group">
                    <span class="pill">NIST CSF</span>
                    <span class="pill">MITRE ATT&CK® Cloud</span>
                    <span class="pill">ISO 27001:2022</span>
                    <span class="pill">SOC2 Type II</span>
                    <span class="pill">CIS Benchmarks</span>
                </div>
                <hr>
                <div class="stat-header" style="margin-top: 6px;">
                    <i class="fas fa-tools"></i> Toolchain & Tech Stack
                </div>
                <div class="pill-group">
                    <span class="pill"><i class="fab fa-aws"></i> AWS Security Hub</span>
                    <span class="pill"><i class="fas fa-chart-line"></i> Splunk ES</span>
                    <span class="pill"><i class="fas fa-code"></i> Terraform</span>
                    <span class="pill"><i class="fab fa-docker"></i> Falco</span>
                    <span class="pill"><i class="fas fa-fire"></i> Wazuh</span>
                    <span class="pill"><i class="fas fa-cloud"></i> Prisma Cloud</span>
                    <span class="pill"><i class="fas fa-shield"></i> OPA / Rego</span>
                </div>
            </div>

            <div class="framework-box">
                <div class="stat-header">
                    <i class="fas fa-brain"></i> Recent Threat Intel & Research
                </div>
                <div class="about-text" style="margin-bottom: 0.5rem; font-size:0.85rem;">
                    🔍 Investigating cloud-native defense strategies against Log4j2 variant & serverless cryptojacking.  
                    📄 Co-authored "Zero Trust for Multi-Cloud: Practical Guardrails" (Q1 2025).  
                    🛡️ Active contributor to Sigma rules for cloud detection & open-source CSPM tools.
                </div>
                <div style="display: flex; gap: 1rem; margin-top: 12px; flex-wrap: wrap;">
                    <span class="status-badge"><i class="fas-regular fa-circle-check"></i> CVE-2025-1004 analysis complete</span>
                    <span class="status-badge"><i class="fas fa-chart-network"></i> Cloud threat report v2.3</span>
                </div>
            </div>
        </div>
    </div>

    <!-- footer with authenticity badge, uptime / availability and professional creds -->
    <div class="footer-note">
        <div><i class="fas fa-shield-haltered"></i> PGP Key fingerprint: 3A4F 9B2C 8D71 E5FA 22CD   ·   Zero Trust advocate</div>
        <div class="status-badge"><i class="fas fa-bolt"></i> Currently leading Cloud Security IR team @ DefSecOps</div>
        <div><i class="fas fa-laptop-code"></i> Available for security consulting & speaking engagements</div>
    </div>
    <!-- subtle extra line for professionalism -->
    <div style="background: white; padding: 0.4rem 2rem; border-top: 1px solid #ecf3f7; text-align: right; font-size: 0.7rem; color: #7f9ab0;">
        <i class="fas fa-fingerprint"></i> Signed commit verification | Security.txt compliant
    </div>
</div>
</body>
</html>
