# AURORA CIRCUIT 3D

Unity 3D maze survival game. Target editor: Unity 2022.3.62f1.

## নতুন পরিচয় ও ডিজাইন
- Project title: Aurora Circuit 3D
- Color theme: Midnight Navy, Glacier Cyan, Coral Magenta, Amber and Electric Blue
- নতুন material palette ও নতুন menu branding
- চারটি ঘূর্ণায়মান cube hazard; স্পর্শ করলে Lose
- Blue exit gate-এ পৌঁছালে Win

## আলাদা Scene
- `Assets/Scenes/MainMenu.unity`: শুধু solid navy background এবং menu UI। এখানে maze board, player, walls বা gameplay objects render হয় না।
- `Assets/Scenes/GameScene.unity`: সম্পূর্ণ 3D gameplay, maze, player, rotating hazards এবং exit gate।

## Controls
- W / A / S / D অথবা Arrow Keys: player চালানো
- ESC: Pause / Resume
- Restart: level আবার শুরু
- Main Menu: আলাদা menu scene-এ ফিরে যাওয়া

## Unity-তে চালানো
1. ZIP Extract করো।
2. Unity Hub থেকে `Aurora_Circuit_3D_Project` folder Add/Open করো।
3. `Assets/Scenes/MainMenu.unity` ওপেন করো।
4. Play চাপো।
5. `START CHALLENGE` চাপলে আলাদা `GameScene` লোড হবে।

## Scripts
- `GameBootstrap.cs`: gameplay board, camera, movement, HUD, pause, win/loss
- `MainMenuController.cs`: isolated main menu; gameplay objects render করে না
- `RotatingHazard.cs`: ঘূর্ণায়মান cube hazards
- `HazardTrigger.cs`: hazard collision-এ Lose
- `GoalTrigger.cs`: exit gate-এ পৌঁছালে Win

## Copyright
`COPYRIGHT.txt`-এ project-specific notice রয়েছে। জমা দেওয়ার আগে প্রকৃত creator/rights-holder-এর তথ্য এবং প্রতিষ্ঠানের attribution rules যাচাই করো। Unity ও third-party packages তাদের নিজ নিজ মালিকের সম্পত্তি।
