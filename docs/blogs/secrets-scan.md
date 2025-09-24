## 🔐 Secret Scanning in MERN Stack with Gitleaks

As part of secure DevOps practices, it's crucial to ensure that no **API keys**, **credentials**, or other sensitive data are exposed in our repositories. In this post, we walk through how we integrated **Gitleaks**, a popular secret scanning tool, into our **MERN Stack project** to detect any accidental exposures.

---

## 🛠️ Project Structure

We used a full-featured ERP/CRM MERN Stack application. Below is the simplified project structure:

```

MERN-Stack/
├── backend/
│   ├── src/
│   │   ├── app.js
│   │   ├── server.js
│   │   ├── controllers/
│   │   ├── routes/
│   │   └── ...
│   └── package.json
├── frontend/
│   └── ...

````

---

## ⚙️ Tool Used

### ✅ Gitleaks

> Gitleaks is a SAST tool for detecting and preventing hardcoded secrets like passwords, API keys, and tokens in Git repos.

**Installation** (Linux):
```bash
curl -sSL https://github.com/gitleaks/gitleaks/releases/latest/download/gitleaks_$(uname -s)_$(uname -m).tar.gz | tar -xz
sudo mv gitleaks /usr/local/bin/
````

---

## 🔍 Running the Secret Scan

We navigated to the root of the MERN backend project and executed:

```bash
cd ~/vd/MERN-Stack/MERN-Stack
gitleaks detect --source .
```

### 📊 Output:

```
5:57PM INF 1989 commits scanned.
5:57PM INF scan completed in 9.87s
5:57PM WRN leaks found: 168
```

✅ **Success!** Gitleaks scanned the entire commit history and flagged **168 potential leaks**.

---
## ✅ Conclusion

Secret scanning is **non-negotiable** in modern software development. Tools like **Gitleaks** help automate this and integrate seamlessly into CI/CD pipelines, catching issues before they hit production.

**Next Steps:**

* Rotate any compromised credentials.
* Add `.env` to `.gitignore`.
* Use `.gitleaks.toml` for custom rules (optional).
* Integrate with GitHub Actions for CI.

---

