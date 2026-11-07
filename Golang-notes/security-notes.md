1. `supply chain security risk` sample 
NOTE: Never serve http.DefaultServeMux in production

- Don't write: http.ListenAndServe(addr, http.DefaultServeMux)
  or http.ListenAndServe(addr, nil). Both serve DefaultServeMux.
- Why: DefaultServeMux is an exported, package-level (global) variable
  in net/http. Any imported package can register handlers on it,
  usually silently inside an init() function that runs on import
  (net/http/pprof does exactly this).
- Risk: a third-party dependency, or one of its own dependencies,
  can expose hidden endpoints on your service without your knowledge.
  This is a supply chain security risk.
- Fix: create your own mux with http.NewServeMux() and register every
  route explicitly (e.g. debug.Mux()). It is a local value that no
  other package can reach.
- Note: packages may still register on DefaultServeMux; that is harmless
  as long as no port serves it. The danger is serving it, not registering.
- OK only for toy programs and training examples.

---
