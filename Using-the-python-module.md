**Importing the module:**
```python
import DomFu as df
```
## using individual modules to query the subdomains:
The modules mentioned in this section takes in a string(s) as an input and returns a python list. If a certain module fails to retrieve domain names or finds no domain name then it will return an empty python list. You can always refer to the python docstring if you are stuck.
* **crt.sh**
```python
df.fetchCrtSh(domain)
```
* **Bufferover.run**
```python
df.fetchBufferOverRun(domain)
```
* **Hackertarget**
```python
df.fetchHackerTarget(domain)
```
* **Threatcrowd**
```python
df.fetchThreatCrowd(domain)
```
* **Virustotal**
```python
df.fetchVirusTotal(dom)
```
* **Shodan**
```python
df.fetchShodan(domain, api_key)
```
* **Chaos**
```python
df.fetchChaos(domain, api_key)
```

## Prober:
DomFu comes with a default domain prober to validate your domain names. It checks for HTTP and HTTPS services which are running. You can use the same light-weight prober used in DomFu by importing the module:
```python
df.Probe(dom _lst)
```

The prober takes in a python list and gives out a python list as an output.