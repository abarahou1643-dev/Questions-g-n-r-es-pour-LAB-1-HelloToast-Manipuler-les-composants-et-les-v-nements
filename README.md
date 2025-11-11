
#  HelloToast - Application Android

##  Liens du Projet
- ** Code Source** : [(https://drive.google.com/file/d/1ifMwbSB_YDwrdPRc9CPEN7kBYXxMiOrp/view?usp=sharing)]


##  Vidéo de Démonstration


https://github.com/user-attachments/assets/8cc6b6ee-58e1-4387-89ee-00d2699b8d86



##  Description
**HelloToast** est une application Android simple développée dans le cadre d'un TP pédagogique. Cette application démontre les concepts fondamentaux de la création d'interfaces utilisateur et de la gestion d'événements sur Android.

## Fonctionnalités
-  **Affichage d'un compteur** numérique au centre de l'écran
-  **Bouton "Afficher un message"** : Affiche un message Toast temporaire
-  **Bouton "Incrémenter le compteur"** : Augmente la valeur du compteur de 1 à chaque clic

## Technologies Utilisées
- **Langage** : Java
- **SDK Minimum** : API 24 (Android 7.0 Nougat)
- **Interface** : XML Layout (LinearLayout)
- **Composants** : TextView, Button, Toast

##  Structure du Projet
```
HelloToast/
├── app/
│   ├── src/main/
│   │   ├── java/com/example/hellotoast/
│   │   │   └── MainActivity.java
│   │   ├── res/layout/
│   │   │   └── activity_main.xml
│   │   └── AndroidManifest.xml
```

##  Fichiers Principaux

###  `activity_main.xml`
```xml
<LinearLayout>
    <TextView android:id="@+id/text_count" android:text="0"/>
    <Button android:id="@+id/button_toast" android:text="Afficher un message"/>
    <Button android:id="@+id/button_count" android:text="Incrémenter le compteur"/>
</LinearLayout>
```

###  `MainActivity.java`
```java
public class MainActivity extends AppCompatActivity {
    private int count = 0;
    private TextView textCount;
    
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        // Initialisation et gestion des événements
    }
}
```

##  Installation et Exécution

### Prérequis
- Android Studio (version récente)
- SDK Android API 24+
- Émulateur Android ou appareil physique

### Étapes
1. **Cloner le projet**
   ```bash
   git clone [url-du-projet]
   ```

2. **Ouvrir avec Android Studio**
   - File → Open → Sélectionner le dossier HelloToast

3. **Compiler et exécuter**
   - Cliquer sur le bouton  (Run)
   - Choisir un émulateur ou appareil connecté

##  Objectifs Pédagogiques
Ce projet permet d'apprendre :
-  Création d'interfaces avec XML
-  Liaison entre code Java et layout XML
-  Gestion des événements utilisateur (clics)
-  Utilisation des composants Android de base
-  Mise à jour dynamique de l'interface



