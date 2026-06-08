
# LAB 18 : ViewModel et LiveData en Android

**Analyste : Youssra Norddine**

## Objectifs

- Expliquer pourquoi une variable locale d'Activity est perdue lors d'une rotation d'écran (changement de configuration).
- Montrer les limites de `onSaveInstanceState()` pour la conservation d'état.
- Présenter `ViewModel` (qui survit aux recréations d'Activity) et `LiveData` (aware du lifecycle : met à jour l'UI uniquement lorsque l'Activity est active).
- Explorer les concepts associés : `LifecycleOwner`, `Observer`, `ViewModelStore`, `MutableLiveData` vs `LiveData`, `setValue` vs `postValue`.
- Valider le comportement par des scénarios réels : rotations multiples, changement de thème, arrêt du processus, mises à jour depuis un thread en arrière-plan.
- Appliquer les bonnes pratiques Android (Jetpack Lifecycle 2.10.0).

> Note : `postValue` est adapté pour les mises à jour depuis des threads en arrière-plan.

## Architecture

MVVM (Model - View - ViewModel)

Activity (View)
  ↓ observe
LiveData
  ↓
ViewModel (logique métier)

## Configuration

- Langage : Java
- Minimum SDK : API 24
- Jetpack Lifecycle : 2.10.0

## Dépendances

def lifecycle_version = "2.10.0"

implementation "androidx.lifecycle:lifecycle-viewmodel:$lifecycle_version"
implementation "androidx.lifecycle:lifecycle-livedata:$lifecycle_version"

## Interface utilisateur

Affichage : un compteur.
Boutons :
- ➕ Incrémenter
- ➖ Décrémenter
- 🔄 Réinitialiser

## Partie 1 — Version classique (problème)

Variable locale dans l'Activity :

private int count = 0;

Problèmes :
- Perte de la valeur lors de la rotation d'écran.
- Nécessité d'une gestion manuelle via `onSaveInstanceState()`.
- Code difficile à maintenir.

## Partie 2 — Version moderne (solution)

### ViewModel (exemple)

public class CounterViewModel extends ViewModel {
    private final MutableLiveData<Integer> count = new MutableLiveData<>(0);

    public LiveData<Integer> getCount() {
        return count;
    }

    public void increment() {
        count.setValue(count.getValue() + 1);
    }
}

### Observation de la LiveData

viewModel.getCount().observe(this, value -> {
    tvCount.setText(String.valueOf(value));
});

### Résultats

- Données conservées après rotation ✅
- UI mise à jour automatiquement ✅
- Architecture plus propre (MVVM) ✅
- Pas de memory leak détecté ✅

## Tests réalisés

- Rotation écran : ✅ Données conservées
- Changement de thème : ✅ OK
- Process death : ⚠️ nécessite `SavedStateHandle` pour persistance avancée
- Thread background : ✅ utiliser `postValue`

Astuce : `count.postValue(current + 1);` depuis un thread en arrière-plan.

`SavedStateHandle` permet de restaurer l'état après un kill du processus.

## Comparaison

Critère | Classique | ViewModel
---|---:|:---
Rotation | ❌ | ✅
Mise à jour UI auto | ❌ | ✅
Aware du lifecycle | ❌ | ✅
Code maintenable | ❌ | ✅

## Conclusion

Avec `ViewModel` et `LiveData`, on conserve l'état utilisateur lors des changements de configuration, l'UI reste cohérente, et le code adopte une architecture moderne et maintenable conforme aux recommandations Jetpack.

Ce laboratoire fournit une base simple mais solide pour appliquer MVVM dans n'importe quelle application (listes, formulaires, compteurs, etc.).

## Aperçu

<img width="462" height="953" alt="lab18" src="https://github.com/user-attachments/assets/4b65bf13-b8f7-48cb-b5be-cacec0de3100" />

<img width="396" height="913" alt="lab18 2" src="https://github.com/user-attachments/assets/3ef859ce-1233-4b92-b5cf-027eb382e073" />

<img width="424" height="907" alt="lab18 3" src="https://github.com/user-attachments/assets/0348d977-040b-4ab8-91ed-40279cdcecd3" />



