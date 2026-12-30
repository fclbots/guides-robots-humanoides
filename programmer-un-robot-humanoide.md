# Programmer un robot humanoïde : outils et étapes

Pour programmer un robot humanoïde, on utilise le SDK du constructeur, un simulateur et une phase de tests sur le vrai robot. Ce guide prend l'exemple du Booster T2, programmable en Python et en C++.

Guide tenu par [FCL BOTS](https://fclbots.com), qui vend, loue et programme des robots humanoïdes en France. Notre code n'est pas publié ici. Les outils cités appartiennent à leurs auteurs.

## Les deux niveaux de commande

**Le niveau haut** donne des ordres simples : avancer, tourner, saluer, lancer un geste enregistré. L'équilibre est géré par le constructeur. C'est le bon point de départ.

**Le niveau bas** commande chaque articulation. Il permet de créer des mouvements nouveaux, et il peut aussi faire tomber le robot. On n'y touche qu'avec un robot suspendu ou retenu, et un arrêt d'urgence à portée de main.

## Les outils

| Besoin | Outil | Licence |
|---|---|---|
| Commander un robot Booster en Python ou C++ | [Booster SDK](https://github.com/BoosterRobotics/booster_robotics_sdk) | Apache 2.0 |
| Entraîner un mouvement par renforcement dans Isaac Lab | [booster_train](https://github.com/BoosterRobotics/booster_train) | Apache 2.0 |
| Faire tourner le même programme en simulation et sur le robot | [booster_deploy](https://github.com/BoosterRobotics/booster_deploy) | Apache 2.0 |
| Modèles 3D des K1, T1 et T2 | [booster_assets](https://github.com/BoosterRobotics/booster_assets) | BSD 3 |
| Modèles de robots pour MuJoCo | [MuJoCo Menagerie](https://github.com/google-deepmind/mujoco_menagerie) | selon le robot |
| Relier capteurs, moteurs et programmes | [ROS 2](https://docs.ros.org/en/rolling/) | selon le paquet |

## Créer un mouvement, étape par étape

1. **Choisir une référence.** Une capture de mouvement ou une animation, courte et lisible.
2. **L'adapter au robot.** Les bras et les jambes d'un humanoïde n'ont ni les longueurs ni les limites d'un corps humain.
3. **L'entraîner dans un simulateur.** Le robot virtuel répète le geste des milliers de fois et apprend à garder l'équilibre.
4. **Varier les conditions.** On change le frottement du sol, la masse et les poussées. Sans cela, le geste réussit à l'écran et échoue sur le vrai sol.
5. **Passer sur le robot.** D'abord retenu, puis libre, à vitesse réduite, sur un sol plat et dégagé.
6. **Mesurer.** Combien de réussites sur vingt essais ? Un geste montré au public doit réussir à chaque fois.

## Les erreurs fréquentes

* Tester un geste neuf avec une batterie presque vide.
* Oublier la chaleur des moteurs après plusieurs passages.
* Régler les gains sur le robot sans noter les valeurs de départ.
* Compter sur le wifi du lieu. Mieux vaut un réseau à soi, ou un programme qui tourne dans le robot.

## Faire parler le robot en français

Il faut un micro qui résiste au bruit, une reconnaissance vocale en français, une réponse courte et une voix claire. Le point difficile est le bruit de la salle, plus que la langue. Prévoyez toujours une réponse de secours quand le robot n'a pas compris.

## Se faire aider

FCL BOTS programme des gestes, une voix en français et des comportements sur mesure : [fclbots.com/developpement-robot-humanoide](https://fclbots.com/developpement-robot-humanoide). Documentation du constructeur : [docs.booster.tech](https://docs.booster.tech/developer-guide/). Mis à jour le 30 décembre 2026.
