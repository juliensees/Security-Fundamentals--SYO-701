### Quantitative Risk Assessment

    * figuring out whether it's worth a certain amount of cybersecurity spending, to secure an asset... depends on its value and the cost of security

 - Based on numeric values. 
       - Asset Value (AV) vs Exposure Factor (EF). 
        * AV - how much something generates in income (could be per day). 
             --- $24,000/day. 
        * EF - percentage of asset value loss when a negative incident occurs. 
             --- Risk of downtime (3hrs) / 24 hrs a day = 12.5%. 

  - Single Loss Expectancy (SLE) - how much loss is experienced during what negative incident. 
        * multiply asset value (AV) by the exposure factor (EF)

  - Annual Rate of Occurrence (ARO) - how many times an incident is expected to happen per year. 
  - Downtime Cost - lost revenue/productivity while a system is offline

    * ALE formula - Annualized Loss Expectancy. 
          * ALE = SLE X ARO. 
        - used to exstimate the expected financial loss from a risk over the course of one year 

### Qualitative Risk Assessment

     * more based on subjective opinions of threat likelihood/impact vs hard numbers (quantitative)

     - Risk Register. 
         - centralized list of risks, severities, responsibilies, and mitigations. 
           - IRP - incident response plan

 ### Security & Information Life Cycle

    - Collection. 
       - Data consent   
          - GDPR rules = european citizens have right to remove data, etc  
            - ONLY ANONYMIZED DATA CAN BE COLLECTED... LIMITED MARKETING VALUE. 

      * Anonymization Techniques  
         - Pseudo-anonymization. 
             - replace PII with fake identifiers. 
         - Data minimization. 
             - limit stored/retained sensitive data. 
         - Tokenization    
             - a digital token authorizes access instead of the original CC credentials  
         - Data Masking. 
             - masked out CC number digits on a receipt

 ### Data Destruction

  - Physical    
      - Burning, pulping, shredding.   
  - Digital Data. 
      - storage device end-of-life policies  
          - Reuse? Donate? Destroy?  
          - Update asset inventory to reflect what happened/where they go. 
   - Digital Media Sanitization. 
      - Data is still recoverable. 
          - deleted files, repartitioned, or reformatted drives. 
      - Disk Wiping Tools  
          - SSD and HD. 
              - Multiple pass disk overwrites will make the original data unrecoverable. 
          - HD only. 
              - degaussing
           
   - Digital Media Sanitization  
      - Cryptographic Erasure. 
          - destroy storage media decryption key --- if a drive is encrypted... destroy the decrypt key... no way to view drive  
          - self-encrypting drives (SEDs)
