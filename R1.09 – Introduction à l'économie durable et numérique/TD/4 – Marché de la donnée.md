> [!note]
> **Version simple – l'essentiel en 3 minutes**
> Le TD4 demande de présenter une organisation qui **vit grâce aux données qu'elle recueille**, choisie dans une des 3 composantes de l'économie numérique. Exemple travaillé ici : **Spotify** (musique en ligne). Ce n'est pas un corrigé officiel : adapte avec ton organisation.
>
> - **3 composantes** : le cœur produit l'infrastructure (matériel, logiciels, télécoms), le cercle du milieu vend du **contenu numérique** (e-commerce, services en ligne, jeux vidéo, musique), le cercle extérieur regroupe les secteurs traditionnels **utilisateurs des TIC** (banque, transport, santé…).
> - Une donnée ne vaut rien toute seule : **collecte → stockage → analyse → valorisation**. C'est la dernière étape qui rapporte.
> - **Effet de réseau** : plus il y a d'utilisateurs, plus le service est utile, donc plus il attire d'utilisateurs. Cercle vertueux… qui mène souvent au monopole.
> - **Situation stratégique** : maîtriser des données que les concurrents n'ont pas = une **barrière à l'entrée**.
>
> **Test rapide** : si Spotify perdait d'un coup tout l'historique d'écoute de ses utilisateurs, que resterait-il de son avantage sur un nouvel entrant ? (Réponse : presque rien — c'est la donnée, pas le catalogue, qui fait la différence.)

> [!warning]
> **Pièges à éviter**
> - Confondre **collecter** et **valoriser** : un stock de données non analysé coûte du stockage et ne rapporte rien.
> - Dire « c'est gratuit donc il n'y a pas de modèle économique » : la gratuité est financée par la pub ciblée, le premium ou les commissions. L'utilisateur paie en **données et en attention**.
> - Placer l'organisation dans la mauvaise composante : Spotify ne fabrique ni matériel ni réseau, c'est du **contenu numérique**.

---

## 1. L'énoncé en résumé

Choisir une organisation (entreprise, organisme, association) dans une des 3 composantes du schéma, puis expliquer en 2 à 4 slides et 3 minutes d'oral :

1. En quoi elle fonctionne **grâce aux données** qu'elle recueille ?
2. Comment elle les **extrait, les valorise** et en tire un bénéfice financier ?
3. En quoi cette maîtrise la place en **« situation stratégique »** ou lui donne un **« effet de réseau »** ?
4. Quel **modèle économique** elle utilise — ou devrait utiliser ?

## 2. Les 3 composantes de l'économie numérique

| Composante | Qui | Idée clé |
| --- | --- | --- |
| **Secteurs producteurs des STIC** (cœur) | Matériel et composants, logiciels et services informatiques, télécommunications | Pas de numérique sans infrastructure |
| **Contenu numérique** (milieu) | E-commerce, services en ligne, jeux vidéo, musique en ligne | Existence liée uniquement à l'émergence du numérique |
| **Secteurs utilisateurs des TIC** (extérieur) | Agriculture, banque, distribution, santé, tourisme, transport, automobile… | Pas de croissance ni de gains de productivité sans le numérique |

Spotify est dans le cercle du milieu : la musique existait avant, mais le **streaming personnalisé** n'existe que par le numérique. Une banque ou un transporteur aurait aussi été un bon choix : le cercle extérieur valorise aussi ses données (scoring, détection de fraude, optimisation de tournées).

## 3. Exemple de réponse : Spotify

### 3.1 Fonctionner grâce aux données

Le catalogue musical est à peu près le même partout. Ce qui fait revenir l'utilisateur, c'est la **personnalisation** : playlists générées, recommandations, « Découvertes de la semaine ». Elle repose entièrement sur les données d'écoute : titres joués, sautés, répétés, heure, appareil, playlists créées. Sans ces données, Spotify n'est qu'un juke-box géant, interchangeable.

### 3.2 Extraire, valoriser, gagner de l'argent

```mermaid
flowchart LR
    A["Collecte<br>écoutes, skips, likes"] --> B["Stockage<br>historique par utilisateur"]
    B --> C["Analyse<br>profils de goût, similarités"]
    C --> D["Valorisation<br>recommandations, pub ciblée"]
    D --> E["Revenus<br>abonnements premium + publicité"]
    E -->|"plus d'utilisateurs = plus de données"| A
```

- **Extraction** : chaque écoute est enregistrée, l'utilisateur produit la donnée en utilisant le service, sans effort supplémentaire.
- **Valorisation** : profils de goût → recommandations qui fidélisent ; segmentation → publicité ciblée vendue aux annonceurs ; statistiques d'écoute → outil pour les artistes et labels.
- **Bénéfice** : modèle **freemium** — version gratuite financée par la pub, version premium par abonnement. La donnée sert les deux : elle rend le gratuit assez bon pour attirer, et le premium assez personnalisé pour convertir.

### 3.3 Situation stratégique et effet de réseau

- **Situation stratégique** : l'historique d'écoute de centaines de millions d'utilisateurs est une **barrière à l'entrée**. Un nouvel entrant peut licencier le même catalogue, mais pas racheter des années de données de goût : ses recommandations partiront de zéro. C'est une forme de **concurrence imparfaite** (voir CM2).
- **Effet de réseau indirect** : plus d'utilisateurs → plus de données → meilleures recommandations et plus d'audience pour les artistes → plus de contenus exclusifs et de podcasts → plus d'utilisateurs. L'effet n'est pas direct (écouter ne dépend pas de tes amis) mais passe par la donnée et le contenu.

### 3.4 Modèle économique

Freemium + publicité ciblée, adossés à la valorisation des données d'usage. Alternative envisageable : vendre des analyses aux labels (déjà partiellement fait), mais vendre les données personnelles brutes détruirait la confiance — et se heurterait au cadre européen vu au TD3.

## 4. Liens avec le CM

- **Information = facteur de production secondaire** (CM1), devenu ici le facteur décisif : c'est le renversement que le TD veut faire voir.
- **Défaillances de marché** (CM2) : asymétrie d'information (la plateforme sait tout de l'utilisateur, l'inverse non), concurrence imparfaite (barrière par la donnée), externalités (dépendance des artistes à l'algorithme).
- **Régulation** : le **Data Act** et le **DSA** du TD3 répondent exactement à ce pouvoir des détenteurs de données — portabilité, partage, transparence.
- **Agents économiques** : les ménages fournissent gratuitement la matière première (leurs écoutes) en échange du service ; flux réel contre flux de données, là où le TD2 mettait flux réel contre flux monétaire.

## 5. À toi de jouer

> [!tip]
> **Quiz interactif** : 9 questions sur les 3 composantes, la chaîne de valorisation, l'effet de réseau et les liens avec le CM, correction expliquée après chaque réponse : [quiz TD4](https://netameow.github.io/mes-cours/test?data=lVjLbhxFFP2V0mzGliaGEJ7DAkU2CCQiHg7ZoCzK3TXjSrqr2lVdI4coUlZ8AOEDIhaQCRIrNii7tPiRfAnn3H5Mz9gOySbpnq66de-55557yw8nq8n8-mxST-aT768fvPuJevX4ibp99L66pUN22qxVblShVe6da9ZmMptYrDz0ZeWjdrWJ8n3arDPvfGmNcqls1sGeJTNT2alu_nKGS1a6MClsG5sps1iYmj-GZh2NTgpvpc-bZ4VRvUlYOsCx-WT-48OJnszfnU0MXPjaqMyEDAst3Ag4NLfaBpgyy-BThYOwwuObSyOn1FyZa5kvS-yFA9GElc0QhXGqsEuHn-6ZdK5WNm_WfqbKFGVX__lA8dx_n6SA6IyKsI9zoqqCz1NWI0QAMrVuEXSsA35J8Giv1DWPN8VMFX5pMzzFmcJvBYMs4776VLxt4zHn7WqeQdvRdIbroHNbW4CH_eosWZVqW9hoOiduf3VIpJigs-t4uI-HMsODB3aTI-3i5ZjMmBCYmJpzG_ENgZmId4scqeS4pOQZzVPJNKBbyqJ8bATHHJ6an7Y93oIFH47h4v_CUeLITDPOuH-p1TZqvTELq0gHkwoH9TLYLBWCvE-kG4narGHqSy8bruarDlw_JJ1waFsrvYIF9RV55kw9uTubnAHaHtDIMinBanhyg268SWn45h8EpKKtcVByPRG5ZZdz6jO4HphCKdDJ3UczKYSFLqJpi-ELDc7O6XtXZw6FJ4WFn_oqzHxREEL16udfVKx9dl8v2xftdPEA3vAZBnwgusD_QB0zRvDO1i0FHDgXuW0vGAKuXS4rgZ09KfBhppxPK5ZyF9H-TMLjcfSnK_2o4FDQVeUDHAIXHEs_880LvJbNc2QS7OqdHFj9XsfqeoEH5uAHqktrUp2EVLOkbVkVrbddxPwI62JNZAe5atb3QOeE7R1iO3JzCd6d8Hy-q1lzVRUpKluoB7Q8HdNz1n4jS7oEkyf9mZXHP0hPBoT2cohXVvc8xi-9_egzq1ErILN1_aqzBOhb49snKl3XWIPo249DwUcayKfaOY_ixcr9A3U4ZaHjrE56ViaAj-ASxaVsngGeyHTCGhwpAVDli006blwQGajjhskrpLVzgx5C0p8yWnJ75LGKqapQ-cwYBVyElee3gaAMMo__LgkVh-K8HiaIrg-QFqkdqTwYDKYCmXecAe8sFrQQeqf0PQ_mSP3S-d70eD8gyPERHvT8FfYMh8NcpUFlxwhax3Z0Ckb6zkQ_mHkYWiK3BqIjLcSe99LyXWJirgkQEsku566QBLScThHuoGbBzEwSDBF4-adojRQrKiFQgpcC1csXB-oHp06hdSj8DrwhzFLHaBdKQ7kKyzyMqLyjASQ7_Mtt1mo3swUCLXTzB848S3hrxaFATuGBA40hlBtMoR2A0STAowHweokqCapGcuhSTBAhhgT6pgCGwwOUug4LqtPAyfd3JeIWpZBJ5PQxSqAgi_8HezVEacpGyNPFDXyKNRU6iFKc6BBs8wwgSCdkELD0erX4Qg-t0JZCDoSA4FcaekHJAxdrXRyoYSHanAei3dKB1YAQy_EjChKjC3zVbHEQuChDCUc2FCgYq-4ldHERQCC-aO2OzLIYOABwFuAkQ6W9YugSRD-4UOWgS2-WxG-bvBBrOGQmxd78DZrR_ihivHVBq73OyggddvwrzferhmZvesPtrhP2kSqdFDbDfxifIHVoLlBbHswXc54VSZ8UHFfYOzBroafrwtJP1iOQXpmdDg-svVCavh_ewtQyjLDqHRBhK0cot6xA0fCjePnq8e9v0b-XqEwQHd7Q0sI67TKa0gmZlZy-evxrF6MsY9_lgmVofmN7gaFNPUHPYwucKW0qAXgw8oSuTOcsihtxgUBjYaVYVBoDy8sXitOATMdD3QBJvEKc4QxnhJ4mH-4W3jFmhc1gw3C64Fr1K8ZHwh1RKqgEWOKmWoqQw9DlxLy64I6aNQShKIBbO4GV3T1mrnR8ABmDFqAExkkjFpdpCubiZg25zmlL1SY7dZ4DK31gyR3pWqubWc0tHvrODsDZCAhxrtEnCI8pknCh_KtgKfW9RyMWHx3fZJ_TuQgsyqEAKvQPxd3j-9GFMvwWdvoOcVVsdIZ0HQUiFMFa5K-boEfJLavmeXba3ygqA_nDSDHcbLrpP8CF0eljWZUrEfI-rsU2qwtwmKoFr1Bw4MWWEZnOdjW6Gwjr4CtMDvhK3zdtmY12242dqwF7k8SCSwCmDKonMUHE7CpYzzFsc15f998iYWfJW0lNn-S9VeIQdPvoxr6KU_Cfg8y1-hoio1f9cLSN55v26ctufzIBd3cLJ9XBmjhlPeKOyqbNluQY-l7EjGTdUhgLokrm4QeuoSk3-5z8kBL23CgTN4zv-aq2EICWJS0iQZze7-8A7PSjZMgddXSTfsCy6S-kKgseaiIEA-WW2lIuN-q9YiUMXP744hzfX--2RsPdy53uA-bFTsS_DQiTB_u1TsivWsArUAVEHNQjUm8G0X69gHyDlmGyZKAhABatqhvkebEDZXCd4QUoQkFlkiJr5bG_RO3hzlhjmCJGWK2LJbCsT1HK2FIlizncbRCeq1JOkg4tSslFu-q-uVUJnpBQAMCxfHtYw9UXLYyPA9KfXFCNw7e-BiKk3rXhlieHs1nfES-4Zft-OSq3kW1sOB4f2cZwYfdm9c2RT1tLthwch7KZoTkctX_JAG9akm79QWqzf-vPUheL9u6j_wA)

## Ce qu'il faut retenir

> [!note]
> Le marché de la donnée, c'est une **chaîne de valeur** (collecte → stockage → analyse → valorisation) qui transforme un facteur secondaire, l'information, en **avantage stratégique** : barrière à l'entrée et effet de réseau. C'est ce pouvoir qui justifie la régulation européenne (Data Act, DSA) vue au TD3.
