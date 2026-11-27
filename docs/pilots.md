# Production review archive

For the current workflow, see [Security reviews for production software](production-review.md). The [case studies](case-studies/README.md) document three completed assessments on private systems and the public benchmarks.

The following dated results describe the original rehearsal. Current checks and supported platforms are listed in [Validation](validation.md).

## Rehearsal results

On 7 December 2026, the Python 3.12 local suite collected 176 tests. It passed 168 and skipped eight platform or optional integration tests. Release validation verified the hashes of 144 catalog notes and 96 retrieval cases. A wheel built from the checkout installed 47 entries across nine client layouts in an empty project. This exercised the installer and CLI; model sessions require client-specific trials.

| Project or fixture | Baseline | After | Independent evidence |
| --- | --- | --- | --- |
| Bundled Kubernetes worker | Four actionable static findings | Two still open, two closed (2/4) | The final handoff executed the manifest policy retest. No cluster was contacted. |
| dvpwa at `4a8f4a43fafcc1b304f1b97d0f0a8dea755a7756` | One high SQL finding and two low crypto candidates | After binding the name as a SQL parameter in the local checkout, one closed (1/3), two remained | A synthetic apostrophe-containing name passed through the original `Student.create` entry point with a mocked database cursor. The driver-argument assertion failed before the change and passed after it. Database execution and deployment remain unverified. |
| Synthetic invoice inventory | Three declared controls | One had verified references (1/3) | Multi-phase regression repeats the evidence across all three modes and checks that it counts once. |
| HTTPS response observer | One exact hostname and one allowed request | A cross-origin redirect stopped after the first response | Run `python evaluation/public_response_tls.py` with OpenSSL available. It substitutes local DNS/dialing and a temporary CA, then exercises real TLS, certificate hostname validation and HTTP parsing on loopback. |


---

📡 free trading signals — daily picks → [https://194-242-56-10.sslip.io/m/gh](https://194-242-56-10.sslip.io/m/gh)
