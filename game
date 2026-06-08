package Fun;

import javax.swing.*;
import java.awt.*;
import java.awt.event.*;
import java.util.ArrayList;
import java.util.List;
import java.util.Random;

@SuppressWarnings("serial")
public class game extends JPanel implements ActionListener, KeyListener, MouseListener {

    // ================= STATES =================
    enum State { MENU, SP_DIFFICULTY, MP_MODE, COUNTDOWN, GAME, SHOP, EQUIP }
    State state = State.MENU;

    // ================= GAME MODE FLAGS =================
    boolean isSingleplayer = false;
    boolean perksEnabled = true;
    int aiDifficulty = 1; // 0=Easy, 1=Medium, 2=Hard
    int menuIndex = 0;
    int spDiffIndex = 0;   // Cursor for SP screen (0=Easy, 1=Medium, 2=Hard, 3=Perks Slider, 4=Start)
    int mpModeIndex = 0;   // Cursor for MP screen

    // ================= AI ENGINE (60FPS LERP & PREDICTION) =================
    int aiReactionDelay = 0;      
    double aiTargetY = 225;       
    int aiBlindTicks = 0;          
    double aiErrorOffset = 0;     

    // ================= BALL ENGINE =================
    double ballX = 400, ballY = 225;
    double dirX = 1, dirY = 0.3;
    double speed = 8.0;
    final double START_SPEED = 8.0;
    int ballSize = 14;
    int totalRallyHits = 0;

    // ================= HYPER EVENT SYSTEM =================
    String activeGlobalEvent = "NONE";
    int eventDurationTicks = 0;

    // ================= PERK ENGINE TRACKING =================
    boolean fakeActive = false;
    double fakeX, fakeY, fakeDirX, fakeDirY, fakeSpeed;
    int fakeLifetimeTicks = 0;
    int realBallMarkerTicks = 0;
    int p1TricksterCooldown = 0, p2TricksterCooldown = 0;

    // BOOMERANG ENGINE
    int boomerangTicks = 0;
    double boomerangSavedDirX = 0;
    int boomerangOwner = 0;

    // NEW PERKS ENGINE Ticks
    int p1FreezeTicks = 0, p2FreezeTicks = 0;
    int chronoShiftTicks = 0;
    int lightningTicks = 0;

    // ================= SCROLL ENGINE (INVENTORY) =================
    int scrollOffset = 0;

    // ================= SHOP CLICK INTERACTION OVERLAYS =================
    int expandedRarityTier = -1; // -1 = None, 0-4 = Active Expanded Category dropdown

    // ================= CHEAT SYSTEM =================
    private List<Integer> cheatBuffer = new ArrayList<>();
    private final int[] CHEAT_CODE = {
        KeyEvent.VK_UP, KeyEvent.VK_UP,
        KeyEvent.VK_DOWN, KeyEvent.VK_DOWN,
        KeyEvent.VK_LEFT, KeyEvent.VK_RIGHT,
        KeyEvent.VK_B
    };
    int cheatFlashTicks = 0;

    // ================= COUNTDOWN =================
    int countdown = 3;
    Timer countdownTimer;

    // ================= PADDLES & PERKS =================
    int p1Y = 180, p2Y = 180;
    int pWidth = 10;
    int basePaddleSpeed = 9;

    String p1Perk = "NONE", p2Perk = "NONE";
    
    // Persistent memory variables to preserve chosen equipment states
    String equippedP1Perk = "NONE";
    String equippedP2Perk = "NONE";
    
    boolean p1ShieldActive = false, p2ShieldActive = false;

    // ================= SCORE =================
    int score1 = 0, score2 = 0;
    final int MAX_SCORE = 3;

    // ================= INPUT =================
    boolean w, s, up, down;

    // ================= ECONOMY & LOOT SYSTEM =================
    int coins = 30;

    String[] paddleSkins = {"WHITE", "RED", "BLUE", "GREEN", "ZEBRA", "LAVA", "NEON", "COSMOS", "RAINBOW", "MATRIX", "GLITCH_SABER", "GOLD_ROYAL", "CYBER_PULSE", "SUPERNOVA"};
    int[] paddleRarity =   {0,     0,     0,      1,       1,       2,       2,       3,        3,         4,          4,             4,             4,              4};

    String[] ballSkins =   {"WHITE", "BLUE", "RED", "ORANGE", "MAGMA", "GLOW", "PLASMA", "DISCO", "CHROME", "METEOR", "VOID", "NEBULOUS", "SINGULARITY"};
    int[] ballRarity =     {0,       0,      0,      1,        1,       2,       2,       2,       4,        3,       4,      4,          4};

    String[] allPerks = {
        "NONE", "BIG_SLOW", "SMALL_FAST", "SPEED_BOOST", "GHOST", "SHRINK",
        "GRAVITY", "MAGNET", "TRICKSTER", "WIND", "TELEPORT", "SHIELD", "MIRROR",
        "HEAVY_BALL", "INSTA_KILL", "TIME_WARP", "GLITCH", "GOD_MODE",
        "BOOMERANG", "FREEZE", "SHADOW_BALL", "BLACK_HOLE", "CHRONO_SHIFT", "LIGHTNING_STRIKE", "GRAVITY_WELL", "DUAL_PADDLE"
    };
    int[] perkRarity = {
        0,      0,          0,            1,             1,       1,
        2,         2,         2,       2,       2,          2,         2,
        3,            3,            3,           4,        4,
        3,            3,            4,           4,            4,              4,                  3,              3
    };

    List<String> unlockedPaddleSkins = new ArrayList<>();
    List<String> unlockedBallSkins = new ArrayList<>();
    List<String> unlockedPerks = new ArrayList<>();

    String p1Skin = "WHITE", p2Skin = "WHITE", ballSkin = "WHITE";

    // ================= CS2 SPIN ANIMATION SYSTEM =================
    boolean isSpinning = false;
    int spinTicks = 0, spinDuration = 120;
    double spinOffset = 0, targetSpinOffset = 0;
    List<String> rouletteItems = new ArrayList<>();
    List<Integer> rouletteRarities = new ArrayList<>();

    String finalRolledItem = "";
    int finalRolledRarity = 0, currentCrateType = 0;

    String lastDrawnItem = "", lastDrawnRarityText = "";
    Color lastDrawnColor = Color.WHITE;
    int notificationFadeTicks = 0;
    float notificationAlpha = 0f;

    double uiGlowIndex = 0;
    int shopIndex = 0, equipCategory = 0, equipIndex = 0;

    int animTick = 0, timeWarpTicks = 0;
    Random rand = new Random();
    Timer timer;

    private Rectangle[] rarityClickZones = new Rectangle[5];

    public game() {
        setPreferredSize(new Dimension(800, 450));
        setBackground(new Color(13, 14, 21));
        setFocusable(true);
        addKeyListener(this);
        addMouseListener(this);

        unlockedPaddleSkins.add("WHITE");
        unlockedBallSkins.add("WHITE");
        unlockedPerks.add("NONE");

        timer = new Timer(16, this); 
        timer.start();
    }

    private double lerp(double start, double end, double percent) {
        return start + percent * (end - start);
    }

    // ================= ADVANCED BOT ENGINE (60FPS INTERPOLATED) =================
    void updateAI() {
        int p2Height = calculateHeight(p2Perk);
        if (aiBlindTicks > 0) {
            aiBlindTicks--;
        } else {
            if (aiReactionDelay <= 0) {
                switch (aiDifficulty) {
                    case 0 -> { 
                        aiReactionDelay = 20; 
                        if (rand.nextInt(100) < 25) { aiBlindTicks = 35; return; }
                        aiErrorOffset = (rand.nextDouble() - 0.5) * 110;
                        aiTargetY = ballY + aiErrorOffset;
                    }
                    case 1 -> { 
                        aiReactionDelay = 8;
                        if (rand.nextInt(100) < 8) { aiBlindTicks = 15; return; }
                        if (dirX > 0) {
                            double distanceToPaddle = 750 - ballX;
                            double calculatedInterceptY = ballY + (dirY / dirX) * distanceToPaddle;
                            aiErrorOffset = (rand.nextDouble() - 0.5) * 45;
                            aiTargetY = calculatedInterceptY + aiErrorOffset;
                        } else {
                            aiTargetY = 225;
                        }
                    }
                    case 2 -> { 
                        aiReactionDelay = 1; 
                        if (dirX > 0) {
                            double tx = ballX;
                            double ty = ballY;
                            double tdirX = dirX;
                            double tdirY = dirY;
                            while (tx < 750) {
                                tx += tdirX * speed;
                                ty += tdirY * speed;
                                if (ty <= 0) { ty = 0; tdirY = Math.abs(tdirY); }
                                if (ty >= 450 - ballSize) { ty = 450 - ballSize; tdirY = -Math.abs(tdirY); }
                            }
                            aiErrorOffset = (rand.nextDouble() - 0.5) * 6; 
                            aiTargetY = ty + (ballSize / 2.0) + aiErrorOffset;
                        } else {
                            aiTargetY = ballY + (ballSize / 2.0);
                        }
                    }
                }
            } else {
                aiReactionDelay--;
            }
        }

        aiTargetY = Math.max(p2Height / 2.0, Math.min(450 - (p2Height / 2.0), aiTargetY));

        double lerpFactor = switch (aiDifficulty) {
            case 0 -> 0.06; 
            case 1 -> 0.14; 
            case 2 -> 0.32; 
            default -> 0.10;
        };

        double interpolatedY = lerp(p2Y, aiTargetY - (p2Height / 2.0), lerpFactor);
        double diffY = interpolatedY - p2Y;
        int maxAppliedSpeed = calculateSpeed(p2Perk);
        if (Math.abs(diffY) > maxAppliedSpeed) {
            diffY = Math.signum(diffY) * maxAppliedSpeed;
        }

        p2Y += (int) diffY;
        p2Y = clamp(p2Y, p2Height);
    }

    // Fixed setup: Singleplayer respects your item loadout choices
    void setupSingleplayerPerks() {
        // Player 1 always uses their customized selection
        p1Perk = equippedP1Perk;
        
        // Perks Slider dictates whether the enemy Bot rolls a perk
        if (perksEnabled) {
            List<String> available = unlockedPerks.isEmpty() ? new ArrayList<>(List.of("NONE")) : unlockedPerks;
            p2Perk = available.get(rand.nextInt(available.size()));
        } else {
            p2Perk = "NONE";
        }
    }

    @Override
    public void actionPerformed(ActionEvent e) {
        animTick++;
        uiGlowIndex = Math.sin(animTick * 0.05) * 0.5 + 0.5;

        if (cheatFlashTicks > 0) cheatFlashTicks--;

        if (isSpinning) {
            spinTicks++;
            double progress = (double) spinTicks / spinDuration;
            double factor = Math.sin(progress * Math.PI / 2);
            spinOffset = targetSpinOffset * factor;
            if (spinTicks >= spinDuration) { isSpinning = false; finalizeUnbox(); }
        }

        if (notificationFadeTicks > 0 && !isSpinning) {
            notificationFadeTicks--;
            if (notificationFadeTicks <= 30) notificationAlpha = Math.max(0f, notificationAlpha - (1f / 30f));
        }

        if (state == State.GAME) {
            if (p1FreezeTicks > 0) p1FreezeTicks--;
            if (p2FreezeTicks > 0) p2FreezeTicks--;
            if (chronoShiftTicks > 0) chronoShiftTicks--;
            if (lightningTicks > 0) lightningTicks--;

            if (eventDurationTicks > 0) {
                eventDurationTicks--;
                if (eventDurationTicks == 0) activeGlobalEvent = "NONE";
            }

            if (chronoShiftTicks > 0 && animTick % 4 != 0) { repaint(); return; }
            if (timeWarpTicks > 0) { timeWarpTicks--; if (animTick % 2 != 0) { repaint(); return; } }

            if (!fakeActive) {
                if (p1TricksterCooldown > 0) p1TricksterCooldown--;
                if (p2TricksterCooldown > 0) p2TricksterCooldown--;
            }
            if (realBallMarkerTicks > 0) realBallMarkerTicks--;

            int currentP1Speed = (p1FreezeTicks > 0) ? 0 : calculateSpeed(p1Perk);

            if (w) p1Y -= currentP1Speed;
            if (s) p1Y += currentP1Speed;
            p1Y = clamp(p1Y, calculateHeight(p1Perk));

            if (isSingleplayer) {
                if (p2FreezeTicks <= 0) updateAI(); 
            } else {
                int currentP2Speed = (p2FreezeTicks > 0) ? 0 : calculateSpeed(p2Perk);
                if (up) p2Y -= currentP2Speed;
                if (down) p2Y += currentP2Speed;
            }
            p2Y = clamp(p2Y, calculateHeight(p2Perk));

            if ((p1Perk.equals("MAGNET") || p1Perk.equals("GRAVITY_WELL")) && ballX < 250 && dirX < 0) {
                int p1Center = p1Y + calculateHeight(p1Perk) / 2;
                dirY += (ballY < p1Center) ? 0.08 : -0.08;
            }
            if ((p2Perk.equals("MAGNET") || p2Perk.equals("GRAVITY_WELL")) && ballX > 550 && dirX > 0) {
                int p2Center = p2Y + calculateHeight(p2Perk) / 2;
                dirY += (ballY < p2Center) ? 0.08 : -0.08;
            }

            if (p1Perk.equals("BLACK_HOLE") || p2Perk.equals("BLACK_HOLE")) {
                double diffY = 225 - ballY, diffX = 400 - ballX;
                double dist = Math.sqrt(diffX*diffX + diffY*diffY);
                if (dist < 300) { dirY += (diffY / dist) * 0.03; normalize(); }
            }

            if (lightningTicks > 0 && animTick % 12 == 0) {
                dirY += (rand.nextBoolean() ? 0.35 : -0.35);
                normalize();
            }

            if (boomerangTicks > 0) {
                boomerangTicks--;
                if (boomerangTicks == 0) {
                    dirX = (boomerangOwner == 1) ? Math.abs(boomerangSavedDirX) : -Math.abs(boomerangSavedDirX);
                    speed += 2.0; normalize();
                }
            }

            if (activeGlobalEvent.equals("FLIP GRAVITY") && animTick % 60 == 0) dirY = -dirY;

            ballX += dirX * speed;
            ballY += dirY * speed;

            if (ballY <= 0) { ballY = 0; dirY = Math.abs(dirY); }
            if (ballY >= 450 - ballSize) { ballY = 450 - ballSize; dirY = -Math.abs(dirY); }

            if (fakeActive) {
                fakeX += fakeDirX * fakeSpeed; fakeY += fakeDirY * fakeSpeed;
                if (fakeY <= 0) { fakeY = 0; fakeDirY = Math.abs(fakeDirY); }
                if (fakeY >= 450 - ballSize) { fakeY = 450 - ballSize; fakeDirY = -Math.abs(fakeDirY); }
                if (fakeX <= 0) { fakeX = 0; fakeDirX = Math.abs(fakeDirX); }
                if (fakeX >= 800 - ballSize) { fakeX = 800 - ballSize; fakeDirX = -Math.abs(fakeDirX); }
                int p1h = calculateHeight(p1Perk);
                if (fakeX <= 30 + pWidth && fakeX + ballSize >= 30 && fakeY + ballSize >= p1Y && fakeY <= p1Y + p1h) {
                    fakeX = 31 + pWidth; fakeDirX = Math.abs(fakeDirX);
                }
                int p2h = calculateHeight(p2Perk);
                if (fakeX + ballSize >= 760 - pWidth && fakeX <= 760 && fakeY + ballSize >= p2Y && fakeY <= p2Y + p2h) {
                    fakeX = 759 - ballSize - pWidth; fakeDirX = -Math.abs(fakeDirX);
                }
                fakeLifetimeTicks--;
                if (fakeLifetimeTicks <= 0) fakeActive = false;
            }

            int p1Height = calculateHeight(p1Perk);
            if (ballX <= 30 + pWidth && ballX + ballSize >= 30 && ballY + ballSize >= p1Y && ballY <= p1Y + p1Height) {
                ballX = 31 + pWidth; dirX = Math.abs(dirX);
                totalRallyHits++; checkGlobalEventTrigger();
                if (p1Perk.equals("TRICKSTER") && !fakeActive && p1TricksterCooldown == 0) triggerTricksterSplit();
                if (p1Perk.equals("FREEZE")) p2FreezeTicks = 50;
                if (p1Perk.equals("CHRONO_SHIFT")) chronoShiftTicks = 90;
                if (p1Perk.equals("LIGHTNING_STRIKE")) lightningTicks = 120;
                triggerPaddleHitEffects(1, p1Perk);
                hitAngle(p1Y, p1Height);
            }

            int p2Height = calculateHeight(p2Perk);
            if (ballX + ballSize >= 760 - pWidth && ballX <= 760 && ballY + ballSize >= p2Y && ballY <= p2Y + p2Height) {
                ballX = 759 - ballSize - pWidth; dirX = -Math.abs(dirX);
                totalRallyHits++; checkGlobalEventTrigger();
                if (p2Perk.equals("TRICKSTER") && !fakeActive && p2TricksterCooldown == 0) triggerTricksterSplit();
                if (p2Perk.equals("FREEZE")) p1FreezeTicks = 50;
                if (p2Perk.equals("CHRONO_SHIFT")) chronoShiftTicks = 90;
                if (p2Perk.equals("LIGHTNING_STRIKE")) lightningTicks = 120;
                triggerPaddleHitEffects(2, p2Perk);
                hitAngle(p2Y, p2Height);
            }

            if (ballX < 0 && p1ShieldActive) { ballX = 35; dirX = Math.abs(dirX); p1ShieldActive = false; speed = START_SPEED; }
            if (ballX > 800 && p2ShieldActive) { ballX = 745; dirX = -Math.abs(dirX); p2ShieldActive = false; speed = START_SPEED; }

            if (ballX < 0) { score2++; checkMatchEnd(2); }
            else if (ballX > 800) { score1++; checkMatchEnd(1); }
        }
        repaint();
    }

    void checkGlobalEventTrigger() {
        if (totalRallyHits >= 5 && activeGlobalEvent.equals("NONE")) {
            int ev = rand.nextInt(3);
            if (ev == 0) { activeGlobalEvent = "SPEED OVERLOAD"; speed += 4.0; }
            else if (ev == 1) { activeGlobalEvent = "ECLIPSE"; }
            else { activeGlobalEvent = "FLIP GRAVITY"; }
            eventDurationTicks = 350; totalRallyHits = 0;
        }
    }

    void triggerTricksterSplit() {
        fakeActive = true; fakeX = ballX; fakeY = ballY; fakeSpeed = speed;
        fakeDirX = dirX; fakeDirY = dirY - 0.4; dirY += 0.4;
        double lenReal = Math.sqrt(dirX*dirX + dirY*dirY); dirX /= lenReal; dirY /= lenReal;
        double lenFake = Math.sqrt(fakeDirX*fakeDirX + fakeDirY*fakeDirY); fakeDirX /= lenFake; fakeDirY /= lenFake;
        fakeLifetimeTicks = 420; realBallMarkerTicks = 60;
    }

    void checkMatchEnd(int lastScorer) {
        fakeActive = false; activeGlobalEvent = "NONE"; eventDurationTicks = 0; totalRallyHits = 0;
        if (score1 >= MAX_SCORE || score2 >= MAX_SCORE) {
            int reward = 0;
            if (isSingleplayer && score1 >= MAX_SCORE) {
                reward = switch (aiDifficulty) { case 0 -> 1; case 1 -> 2; case 2 -> 3; default -> 0; };
            } else if (!isSingleplayer) {
                reward = rand.nextInt(3) + 2; 
            }
            if (score1 >= MAX_SCORE && p1Perk.equals("SHRINK")) reward *= 2;
            if (score2 >= MAX_SCORE && p2Perk.equals("SHRINK")) reward *= 2;
            coins += reward;
            resetGame();
        } else {
            ballX = 400; ballY = 225; speed = START_SPEED;
            dirX = (lastScorer == 1) ? -1 : 1;
            dirY = rand.nextDouble() * 2 - 1;
            normalize();
            p1TricksterCooldown = 0; p2TricksterCooldown = 0;
        }
    }

    void triggerPaddleHitEffects(int player, String perk) {
        if (perk.equals("INSTA_KILL")) speed *= 1.35;
        else if (perk.equals("HEAVY_BALL")) speed = Math.max(4.0, speed - 1.5);
        else speed += 0.5;
        if (perk.equals("WIND")) { speed += 3.0; dirY += (rand.nextBoolean() ? 0.6 : -0.6); normalize(); }
        if (perk.equals("BOOMERANG")) { boomerangTicks = 28; boomerangOwner = player; boomerangSavedDirX = dirX; dirX = -dirX; }
        if (perk.equals("SHADOW_BALL")) realBallMarkerTicks = 50;
        if (perk.equals("TIME_WARP")) timeWarpTicks = 90;
        if (perk.equals("GLITCH")) ballX += dirX * (rand.nextInt(40) + 40);
    }

    int calculateHeight(String perk) {
        return switch (perk) {
            case "BIG_SLOW" -> 140; case "SMALL_FAST" -> 55; case "SHRINK" -> 45; case "GOD_MODE" -> 220;
            default -> 85;
        };
    }

    int calculateSpeed(String perk) {
        return switch (perk) {
            case "BIG_SLOW" -> (int)(basePaddleSpeed * 0.6);
            case "SMALL_FAST" -> (int)(basePaddleSpeed * 1.45);
            case "SPEED_BOOST" -> (int)(basePaddleSpeed * 1.3);
            case "GHOST" -> (int)(basePaddleSpeed * 0.85);
            default -> basePaddleSpeed;
        };
    }

    void startCountdown() {
        state = State.COUNTDOWN; countdown = 3;
        p1ShieldActive = p1Perk.equals("SHIELD");
        p2ShieldActive = p2Perk.equals("SHIELD");
        if (countdownTimer != null) countdownTimer.stop();
        countdownTimer = new Timer(1000, e -> {
            countdown--;
            if (countdown <= 0) { ((Timer)e.getSource()).stop(); state = State.GAME; }
        });
        countdownTimer.start();
    }

    void hitAngle(int paddleY, int height) {
        dirY = (ballY + (ballSize/2.0) - (paddleY + (height / 2.0))) / (height / 2.0);
        normalize();
    }

    void normalize() { double len = Math.sqrt(dirX*dirX + dirY*dirY); dirX /= len; dirY /= len; }
    int clamp(int y, int height) { return Math.max(0, Math.min(450 - height, y)); }

    void resetGame() {
        score1 = 0; score2 = 0; speed = START_SPEED; fakeActive = false;
        isSingleplayer = false; state = State.MENU;
    }

    // ================= ROULETTE ENGINE =================
    void triggerSpinAnimation(int type) {
        int cost = (type == 2) ? 2 : 1;
        if (coins < cost || isSpinning) return;
        coins -= cost;
        currentCrateType = type; isSpinning = true; spinTicks = 0; spinOffset = 0; notificationAlpha = 0f;
        rouletteItems.clear(); rouletteRarities.clear();
        if (type == 0) { finalRolledRarity = rollRarity(); List<String> pool = getPool(paddleSkins, paddleRarity, finalRolledRarity); finalRolledItem = pool.get(rand.nextInt(pool.size())); }
        else if (type == 1) { finalRolledRarity = rollRarity(); List<String> pool = getPool(ballSkins, ballRarity, finalRolledRarity); finalRolledItem = pool.get(rand.nextInt(pool.size())); }
        else { finalRolledRarity = rollRarity(); List<String> pool = getPool(allPerks, perkRarity, finalRolledRarity); finalRolledItem = pool.get(rand.nextInt(pool.size())); }
        int winIndex = 32; int itemWidth = 110;
        for (int i = 0; i < 45; i++) {
            if (i == winIndex) { rouletteItems.add(finalRolledItem); rouletteRarities.add(finalRolledRarity); }
            else {
                int dr = rollRarity();
                if (type == 0) { List<String> p = getPool(paddleSkins, paddleRarity, dr); rouletteItems.add(p.get(rand.nextInt(p.size()))); }
                else if (type == 1) { List<String> p = getPool(ballSkins, ballRarity, dr); rouletteItems.add(p.get(rand.nextInt(p.size()))); }
                else { List<String> p = getPool(allPerks, perkRarity, dr); rouletteItems.add(p.get(rand.nextInt(p.size()))); }
                rouletteRarities.add(dr);
            }
        }
        int centerViewport = 720 / 2;
        targetSpinOffset = (winIndex * itemWidth) - centerViewport + (itemWidth / 2);
    }

    void finalizeUnbox() {
        if (currentCrateType == 0 && !unlockedPaddleSkins.contains(finalRolledItem)) unlockedPaddleSkins.add(finalRolledItem);
        if (currentCrateType == 1 && !unlockedBallSkins.contains(finalRolledItem)) unlockedBallSkins.add(finalRolledItem);
        if (currentCrateType == 2 && !unlockedPerks.contains(finalRolledItem)) unlockedPerks.add(finalRolledItem);
        setDrawResult(finalRolledItem, finalRolledRarity, currentCrateType == 0 ? "Paddle Skin" : currentCrateType == 1 ? "Ball Skin" : "Perk");
        notificationAlpha = 1.0f; notificationFadeTicks = 140;
    }

    int rollRarity() {
        int c = rand.nextInt(100);
        if (c < 3) return 4; if (c < 8) return 3; if (c < 20) return 2; if (c < 50) return 1; return 0;
    }

    List<String> getPool(String[] items, int[] rarities, int r) {
        List<String> p = new ArrayList<>();
        for(int i=0; i<items.length; i++) if (rarities[i] == r) p.add(items[i]);
        if(p.isEmpty()) p.add(items[0]);
        return p;
    }

    Color getRarityColor(int rarity) {
        return switch (rarity) {
            case 4 -> new Color(255, 30, 70); case 3 -> new Color(255, 215, 0);
            case 2 -> new Color(170, 50, 255); case 1 -> new Color(0, 160, 255);
            default -> new Color(140, 145, 160);
        };
    }

    String getRarityName(int rarity) {
        return switch (rarity) { case 4 -> "MYTHIC"; case 3 -> "LEGENDARY"; case 2 -> "EPIC"; case 1 -> "RARE"; default -> "COMMON"; };
    }

    void setDrawResult(String item, int rarity, String type) {
        lastDrawnItem = item; lastDrawnColor = getRarityColor(rarity);
        lastDrawnRarityText = "★ " + getRarityName(rarity) + " " + type + " ★";
    }

    // ================= INPUT =================
    @Override
    public void keyPressed(KeyEvent e) {
        int k = e.getKeyCode();
        if (k == KeyEvent.VK_ESCAPE) { state = State.MENU; expandedRarityTier = -1; return; }

        if (state == State.MENU) {
            cheatBuffer.add(k); boolean match = true;
            for (int i = 0; i < cheatBuffer.size(); i++) {
                if (i >= CHEAT_CODE.length || cheatBuffer.get(i) != CHEAT_CODE[i]) { match = false; break; }
            }
            if (!match) { cheatBuffer.clear(); if (k == KeyEvent.VK_UP) cheatBuffer.add(k); }
            else if (cheatBuffer.size() == CHEAT_CODE.length) { executeUnlockAllCheat(); cheatBuffer.clear(); return; }

            if (k == KeyEvent.VK_UP) menuIndex = (menuIndex - 1 + 4) % 4;
            if (k == KeyEvent.VK_DOWN) menuIndex = (menuIndex + 1) % 4;
            if (k == KeyEvent.VK_ENTER) {
                if (menuIndex == 0) { isSingleplayer = true; spDiffIndex = 0; state = State.SP_DIFFICULTY; }
                if (menuIndex == 1) { isSingleplayer = false; mpModeIndex = 0; state = State.MP_MODE; }
                if (menuIndex == 2) { state = State.SHOP; shopIndex = 0; notificationAlpha = 0f; expandedRarityTier = -1; }
                if (menuIndex == 3) { state = State.EQUIP; equipCategory = 0; equipIndex = 0; scrollOffset = 0; }
            }
        }
        else if (state == State.SP_DIFFICULTY) {
            if (k == KeyEvent.VK_UP) spDiffIndex = (spDiffIndex - 1 + 5) % 5;
            if (k == KeyEvent.VK_DOWN) spDiffIndex = (spDiffIndex + 1) % 5;

            if (spDiffIndex == 3) {
                if (k == KeyEvent.VK_LEFT || k == KeyEvent.VK_RIGHT) {
                    perksEnabled = !perksEnabled;
                }
            }

            if (k == KeyEvent.VK_ENTER) {
                if (spDiffIndex <= 2) {
                    aiDifficulty = spDiffIndex;
                } else if (spDiffIndex == 3) {
                    perksEnabled = !perksEnabled;
                } else if (spDiffIndex == 4) {
                    setupSingleplayerPerks(); // Safely applies your active inventory loadout
                    ballX = 400; ballY = 225; speed = START_SPEED;
                    dirX = 1; dirY = rand.nextDouble() * 2 - 1; normalize();
                    p1Y = 180; p2Y = 180; score1 = 0; score2 = 0;
                    aiReactionDelay = 0; aiBlindTicks = 0;
                    startCountdown();
                }
            }
        }
        else if (state == State.MP_MODE) {
            if (k == KeyEvent.VK_UP) mpModeIndex = (mpModeIndex - 1 + 3) % 3;
            if (k == KeyEvent.VK_DOWN) mpModeIndex = (mpModeIndex + 1) % 3;
            if (k == KeyEvent.VK_ENTER) {
                if (mpModeIndex == 0) { 
                    isSingleplayer = false;
                    p1Perk = equippedP1Perk; // Sync structural state profiles
                    p2Perk = equippedP2Perk;
                    p1ShieldActive = p1Perk.equals("SHIELD"); p2ShieldActive = p2Perk.equals("SHIELD");
                    ballX = 400; ballY = 225; speed = START_SPEED;
                    dirX = 1; dirY = rand.nextDouble() * 2 - 1; normalize();
                    p1Y = 180; p2Y = 180; score1 = 0; score2 = 0;
                    startCountdown();
                }
                if (mpModeIndex == 2) state = State.MENU;
            }
        }
        else if (state == State.SHOP) {
            if (isSpinning) return;
            if (k == KeyEvent.VK_LEFT) { shopIndex = (shopIndex - 1 + 3) % 3; expandedRarityTier = -1; }
            if (k == KeyEvent.VK_RIGHT) { shopIndex = (shopIndex + 1) % 3; expandedRarityTier = -1; }
            if (k == KeyEvent.VK_ENTER) triggerSpinAnimation(shopIndex);
        }
        else if (state == State.EQUIP) {
            if (k == KeyEvent.VK_LEFT) { equipCategory = (equipCategory - 1 + 5) % 5; equipIndex = 0; scrollOffset = 0; }
            if (k == KeyEvent.VK_RIGHT) { equipCategory = (equipCategory + 1) % 5; equipIndex = 0; scrollOffset = 0; }
            int maxItems = getEquipListSize();
            if (maxItems > 0) {
                if (k == KeyEvent.VK_UP) {
                    equipIndex = (equipIndex - 1 + maxItems) % maxItems;
                    if (equipIndex < scrollOffset) scrollOffset = equipIndex;
                    else if (equipIndex == maxItems - 1) scrollOffset = Math.max(0, maxItems - 8);
                }
                if (k == KeyEvent.VK_DOWN) {
                    equipIndex = (equipIndex + 1) % maxItems;
                    if (equipIndex >= scrollOffset + 8) scrollOffset = equipIndex - 7;
                    else if (equipIndex == 0) scrollOffset = 0;
                }
                if (k == KeyEvent.VK_ENTER) equipSelected();
            }
        }
        else if (state == State.GAME) {
            if (k == KeyEvent.VK_W) w = true; if (k == KeyEvent.VK_S) s = true;
            if (!isSingleplayer) {
                if (k == KeyEvent.VK_UP) up = true; if (k == KeyEvent.VK_DOWN) down = true;
            }
        }
    }

    private void executeUnlockAllCheat() {
        coins = 99999;
        unlockedPaddleSkins.clear(); for (String skin : paddleSkins) unlockedPaddleSkins.add(skin);
        unlockedBallSkins.clear(); for (String skin : ballSkins) unlockedBallSkins.add(skin);
        unlockedPerks.clear(); for (String perk : allPerks) unlockedPerks.add(perk);
        cheatFlashTicks = 120;
    }

    int getEquipListSize() {
        if (equipCategory == 0 || equipCategory == 1) return unlockedPaddleSkins.size();
        if (equipCategory == 2) return unlockedBallSkins.size();
        return unlockedPerks.size();
    }

    void equipSelected() {
        switch (equipCategory) {
            case 0 -> p1Skin = unlockedPaddleSkins.get(equipIndex);
            case 1 -> p2Skin = unlockedPaddleSkins.get(equipIndex);
            case 2 -> ballSkin = unlockedBallSkins.get(equipIndex);
            case 3 -> equippedP1Perk = unlockedPerks.get(equipIndex); // Save persistently 
            case 4 -> equippedP2Perk = unlockedPerks.get(equipIndex); // Save persistently
        }
    }

    @Override public void keyReleased(KeyEvent e) {
        int k = e.getKeyCode();
        if (k == KeyEvent.VK_W) w = false; if (k == KeyEvent.VK_S) s = false;
        if (k == KeyEvent.VK_UP) up = false; if (k == KeyEvent.VK_DOWN) down = false;
    }
    @Override public void keyTyped(KeyEvent e) {}

    // ================= MOUSE LISTENERS FOR DROP-DOWN CHANCE INDEX =================
    @Override
    public void mousePressed(MouseEvent e) {
        if (state == State.SHOP && !isSpinning) {
            Point p = e.getPoint();
            for (int i = 0; i < 5; i++) {
                if (rarityClickZones[i] != null && rarityClickZones[i].contains(p)) {
                    if (expandedRarityTier == i) {
                        expandedRarityTier = -1; 
                    } else {
                        expandedRarityTier = i;  
                    }
                    repaint();
                    return;
                }
            }
        }
    }
    @Override public void mouseClicked(MouseEvent e) {}
    @Override public void mouseReleased(MouseEvent e) {}
    @Override public void mouseEntered(MouseEvent e) {}
    @Override public void mouseExited(MouseEvent e) {}

    // ================= RENDERING =================
    @Override
    protected void paintComponent(Graphics g) {
        super.paintComponent(g);
        Graphics2D g2 = (Graphics2D) g;
        g2.setRenderingHint(RenderingHints.KEY_ANTIALIASING, RenderingHints.VALUE_ANTIALIAS_ON);

        if (state == State.GAME && activeGlobalEvent.equals("ECLIPSE")) {
            g2.setColor(new Color(5, 6, 10)); g2.fillRect(0, 0, 800, 450);
        } else {
            g2.setColor(new Color(25, 27, 38, 40));
            for (int i = 0; i < 800; i += 40) g2.drawLine(i, 0, i, 450);
            for (int j = 0; j < 450; j += 40) g2.drawLine(0, j, 800, j);
        }

        if (state != State.GAME && state != State.COUNTDOWN) {
            g2.setColor(new Color(22, 24, 35)); g2.fillRoundRect(645, 20, 125, 32, 6, 6);
            g2.setColor(new Color(255, 215, 0)); g2.setFont(new Font("Segoe UI", Font.BOLD, 14));
            g2.drawString("🪙 " + coins + " CR", 662, 42);
        }

        // ---- MAIN MENU ----
        if (state == State.MENU) {
            g2.setFont(new Font("Impact", Font.ITALIC, 55));
            g2.setColor(new Color(0, 220, 255)); g2.drawString("PONG // ULTIMATE", 140, 110);

            String[] opts = {"SINGLEPLAYER", "MULTIPLAYER", "CRATE MARKET (SHOP)", "INVENTORY & EQUIP"};
            g2.setFont(new Font("Segoe UI", Font.BOLD, 18));
            for (int i = 0; i < opts.length; i++) {
                int y = 210 + (i * 50);
                if (i == menuIndex) {
                    g2.setColor(new Color(255, 215, 0, (int)(150 + uiGlowIndex * 100)));
                    g2.fillRect(140, y - 16, 4, 20);
                    g2.drawString("• " + opts[i], 160, y);
                } else {
                    g2.setColor(new Color(150, 155, 175)); g2.drawString(opts[i], 160, y);
                }
            }
            if (cheatFlashTicks > 0) {
                g2.setFont(new Font("Segoe UI", Font.BOLD, 14)); g2.setColor(new Color(255, 30, 70));
                g2.drawString("★ CHEAT CODE ACTIVATED (ALL UNLOCKED) ★", 40, 420);
            }
            g2.setFont(new Font("Segoe UI", Font.PLAIN, 11)); g2.setColor(new Color(80, 85, 100));
            g2.drawString("↑↓ Navigate  •  ENTER Select  •  ESC Back", 160, 420);
        }

        // ---- SINGLEPLAYER DIFFICULTY SCREEN ----
        if (state == State.SP_DIFFICULTY) {
            g2.setFont(new Font("Impact", Font.PLAIN, 36)); g2.setColor(new Color(0, 220, 255));
            g2.drawString("SINGLEPLAYER SELECTION", 210, 70);
            g2.setFont(new Font("Segoe UI", Font.PLAIN, 13)); g2.setColor(new Color(100, 105, 125));
            g2.drawString("Select Difficulty  •  Adjust Perks Slider  •  Press START", 210, 95);

            String[][] diffData = {
                {"EASY",   "Sluggish & mistake-prone", "+1 CR Reward"},
                {"MEDIUM", "Balanced engine profile",  "+2 CR Reward"},
                {"HARD",   "Flawless predictive block", "+3 CR Reward"}
            };
            Color[] diffColors = { new Color(0, 200, 100), new Color(255, 165, 0), new Color(255, 40, 70) };

            for (int i = 0; i < 3; i++) {
                int cx = 50 + i * 230, cy = 120;
                boolean sel = (spDiffIndex == i);
                boolean active = (aiDifficulty == i);
                g2.setColor(active ? new Color(diffColors[i].getRed(), diffColors[i].getGreen(), diffColors[i].getBlue(), 30) : new Color(18, 20, 29));
                g2.fillRoundRect(cx, cy, 200, 120, 8, 8);
                g2.setColor(sel ? diffColors[i] : (active ? diffColors[i] : new Color(45, 50, 65)));
                g2.setStroke(new BasicStroke(sel ? 2.5f : 1f));
                g2.drawRoundRect(cx, cy, 200, 120, 8, 8);
                g2.setFont(new Font("Segoe UI", Font.BOLD, 16)); g2.setColor(diffColors[i]);
                g2.drawString(diffData[i][0] + (active ? " ✓" : ""), cx + 14, cy + 28);
                g2.setFont(new Font("Segoe UI", Font.PLAIN, 11)); g2.setColor(new Color(150, 155, 175));
                g2.drawString(diffData[i][1], cx + 14, cy + 50);
                g2.setFont(new Font("Segoe UI", Font.BOLD, 11)); g2.setColor(new Color(255, 215, 0));
                g2.drawString(diffData[i][2], cx + 14, cy + 70);
            }

            // PERK SLIDER ENGINE
            int togX = 50, togY = 270;
            boolean togSel = (spDiffIndex == 3);
            g2.setColor(togSel ? new Color(40, 44, 60) : new Color(18, 20, 29)); g2.fillRoundRect(togX, togY, 320, 50, 8, 8);
            g2.setColor(togSel ? new Color(0, 220, 255) : new Color(45, 50, 65));
            g2.setStroke(new BasicStroke(togSel ? 2f : 1f)); g2.drawRoundRect(togX, togY, 320, 50, 8, 8);
            g2.setFont(new Font("Segoe UI", Font.BOLD, 14)); g2.setColor(Color.WHITE);
            g2.drawString("SLIDER - BOT PERKS:", togX + 14, togY + 20);
            
            int sliderX = togX + 150, sliderY = togY + 22, sliderW = 80;
            g2.setColor(new Color(50, 55, 75));
            g2.setStroke(new BasicStroke(4));
            g2.drawLine(sliderX, sliderY, sliderX + sliderW, sliderY);
            
            int knobX = perksEnabled ? (sliderX + sliderW) : sliderX;
            g2.setColor(perksEnabled ? new Color(0, 200, 100) : new Color(255, 40, 70));
            g2.fillOval(knobX - 7, sliderY - 7, 14, 14);
            if(togSel) {
                g2.setColor(Color.WHITE);
                g2.setStroke(new BasicStroke(1f));
                g2.drawOval(knobX - 7, sliderY - 7, 14, 14);
            }
            
            g2.setFont(new Font("Segoe UI", Font.BOLD, 12));
            g2.setColor(perksEnabled ? new Color(0, 220, 120) : new Color(180, 60, 60));
            g2.drawString(perksEnabled ? "ON" : "OFF", togX + 245, togY + 26);
            g2.setFont(new Font("Segoe UI", Font.PLAIN, 10)); g2.setColor(new Color(100, 105, 125));
            g2.drawString("Use <- / -> Keys to modify bot modifier state", togX + 14, togY + 38);

            // Start Button
            int stX = 50, stY = 345;
            boolean stSel = (spDiffIndex == 4);
            g2.setColor(stSel ? new Color(0, 220, 255, 30) : new Color(18, 20, 29)); g2.fillRoundRect(stX, stY, 680, 50, 8, 8);
            g2.setColor(stSel ? new Color(0, 220, 255) : new Color(45, 50, 65));
            g2.setStroke(new BasicStroke(stSel ? 2.5f : 1f)); g2.drawRoundRect(stX, stY, 680, 50, 8, 8);
            g2.setFont(new Font("Segoe UI", Font.BOLD, 18));
            g2.setColor(stSel ? new Color(0, 220, 255) : new Color(150, 155, 175));
            String diffName = new String[]{"EASY","MEDIUM","HARD"}[aiDifficulty];
            g2.drawString("▶  START  [" + diffName + " | Bot Perks: " + (perksEnabled ? "ON" : "OFF") + "]", stX + 200, stY + 31);
        }

        // ---- MULTIPLAYER MODE SCREEN ----
        if (state == State.MP_MODE) {
            g2.setFont(new Font("Impact", Font.PLAIN, 36)); g2.setColor(new Color(0, 220, 255));
            g2.drawString("MULTIPLAYER", 280, 70);

            String[][] mpData = {
                {"LOCAL  [2 Players]", "WASD (Left) vs ARROW KEYS (Right)", "Local Versus Match"},
                {"ONLINE  [Soon™]",    "Server Relay Infrastructure WIP",     "Currently locked"},
                {"← BACK",          "",                                    ""}
            };
            Color[] mpColors = { new Color(0, 200, 100), new Color(100, 100, 130), new Color(150, 155, 175) };

            for (int i = 0; i < 3; i++) {
                int cx = 100, cy = 110 + i * 90;
                boolean sel = (mpModeIndex == i);
                boolean disabled = (i == 1);
                g2.setColor(disabled ? new Color(14, 15, 20) : sel ? new Color(24, 28, 43) : new Color(18, 20, 29));
                g2.fillRoundRect(cx, cy, 600, 70, 8, 8);
                g2.setColor(sel ? mpColors[i] : new Color(45, 50, 65));
                g2.setStroke(new BasicStroke(sel ? 2.5f : 1f));
                g2.drawRoundRect(cx, cy, 600, 70, 8, 8);
                g2.setFont(new Font("Segoe UI", Font.BOLD, 17));
                g2.setColor(disabled ? new Color(70, 75, 90) : sel ? mpColors[i] : new Color(150, 155, 175));
                g2.drawString(mpData[i][0], cx + 24, cy + 28);
                if (!mpData[i][1].isEmpty()) {
                    g2.setFont(new Font("Segoe UI", Font.PLAIN, 12));
                    g2.setColor(disabled ? new Color(50, 55, 70) : new Color(110, 115, 135));
                    g2.drawString(mpData[i][1] + "  •  " + mpData[i][2], cx + 24, cy + 50);
                }
            }
        }

        // ---- COUNTDOWN ----
        if (state == State.COUNTDOWN) {
            g2.setFont(new Font("Impact", Font.PLAIN, 130)); g2.setColor(new Color(255, 215, 0));
            g2.drawString(String.valueOf(countdown), 365, 260);
            if (isSingleplayer) {
                String diffLabel = switch(aiDifficulty) { case 0 -> "EASY"; case 2 -> "HARD"; default -> "MEDIUM"; };
                g2.setFont(new Font("Segoe UI", Font.BOLD, 14)); g2.setColor(new Color(100, 105, 125));
                g2.drawString("VS  BOT  [" + diffLabel + "]", 345, 310);
            }
        }

        // ---- GAMEPLAY RENDERING ----
        if (state == State.GAME) {
            g2.setColor(new Color(255, 255, 255, 15)); g2.drawLine(400, 0, 400, 450);

            if (!activeGlobalEvent.equals("NONE")) {
                g2.setFont(new Font("Impact", Font.PLAIN, 18)); g2.setColor(new Color(255, 60, 100, 180));
                g2.drawString("⚠️ GLOBAL MODIFIER: " + activeGlobalEvent, 310, 25);
            }

            if (isSingleplayer) {
                String diffLabel = switch(aiDifficulty) { case 0 -> "EASY BOT 🤖"; case 2 -> "HARD BOT 🤖"; default -> "MEDIUM BOT 🤖"; };
                g2.setFont(new Font("Segoe UI", Font.BOLD, 11)); g2.setColor(new Color(80, 85, 100));
                g2.drawString(diffLabel, 680, 430);
            }

            if (p1ShieldActive) { g2.setColor(new Color(0, 160, 255, 45)); g2.fillRect(0, 0, 10, 450); }
            if (p2ShieldActive) { g2.setColor(new Color(0, 160, 255, 45)); g2.fillRect(790, 0, 10, 450); }

            if (fakeActive) drawBall(g2, (int)fakeX, (int)fakeY, ballSkin);

            if (p1Perk.equals("DUAL_PADDLE")) drawPaddle(g2, 70, p1Y + 20, p1Skin, calculateHeight(p1Perk) - 30, "NONE");
            if (p2Perk.equals("DUAL_PADDLE")) drawPaddle(g2, 720, p2Y + 20, p2Skin, calculateHeight(p2Perk) - 30, "NONE");

            if (realBallMarkerTicks > 0) {
                if (p1Perk.equals("SHADOW_BALL") || p2Perk.equals("SHADOW_BALL")) {
                    g2.setColor(new Color(255, 255, 255, 50));
                    g2.fillOval((int)ballX - 18, (int)ballY + 8, ballSize, ballSize);
                    g2.fillOval((int)ballX + 18, (int)ballY - 8, ballSize, ballSize);
                }
                g2.setColor(new Color(255, 0, 150)); g2.fillOval((int)ballX, (int)ballY, ballSize, ballSize);
            } else {
                drawBall(g2, (int)ballX, (int)ballY, ballSkin);
            }

            drawPaddle(g2, 30, p1Y, p1Skin, calculateHeight(p1Perk), p1Perk);
            drawPaddle(g2, 760 - pWidth, p2Y, p2Skin, calculateHeight(p2Perk), p2Perk);

            if (p1FreezeTicks > 0) { g2.setColor(new Color(0, 200, 255, 120)); g2.fillRect(30, p1Y, pWidth, calculateHeight(p1Perk)); }
            if (p2FreezeTicks > 0) { g2.setColor(new Color(0, 200, 255, 120)); g2.fillRect(760-pWidth, p2Y, pWidth, calculateHeight(p2Perk)); }

            g2.setFont(new Font("Segoe UI", Font.BOLD, 11));
            if (!p1Perk.equals("NONE")) { g2.setColor(getRarityColor(getRarityForString(allPerks, perkRarity, p1Perk))); g2.drawString(p1Perk, 40, 440); }
            if (!p2Perk.equals("NONE")) { g2.setColor(getRarityColor(getRarityForString(allPerks, perkRarity, p2Perk)));
                int tw = g2.getFontMetrics().stringWidth(p2Perk); g2.drawString(p2Perk, 750 - tw, 440); }

            g2.setFont(new Font("Impact", Font.PLAIN, 42)); g2.setColor(new Color(255, 255, 255, 180));
            g2.drawString(String.valueOf(score1), 340, 60); g2.drawString(String.valueOf(score2), 440, 60);
        }

        // ---- SHOP ----
        if (state == State.SHOP) {
            g2.setFont(new Font("Segoe UI", Font.BOLD, 24)); g2.setColor(Color.WHITE);
            g2.drawString("CRATE MARKETPLACE", 50, 45);
            drawShopCase(g2, 40, 70, "PADDLE BOX", "1 CR", "Awesome finishes & God skins", shopIndex == 0);
            drawShopCase(g2, 290, 70, "BALL BOX", "1 CR", "Cosmic dynamic finishes", shopIndex == 1);
            drawShopCase(g2, 540, 70, "PERK BOX", "2 CR", "Overpowered action modifiers", shopIndex == 2);

            int viewX = 40, viewY = 185, viewW = 720, viewH = 70;
            g2.setColor(new Color(18, 20, 29)); g2.fillRect(viewX, viewY, viewW, viewH);
            g2.setColor(new Color(45, 50, 65)); g2.drawRect(viewX, viewY, viewW, viewH);
            Shape oldClip = g2.getClip(); g2.setClip(viewX + 1, viewY + 1, viewW - 2, viewH - 2);
            if (isSpinning || !rouletteItems.isEmpty()) {
                int itemW = 110;
                for (int i = 0; i < rouletteItems.size(); i++) {
                    int itemX = (int)(viewX + (i * itemW) - spinOffset);
                    if (itemX + itemW > viewX && itemX < viewX + viewW) {
                        Color rarColor = getRarityColor(rouletteRarities.get(i));
                        g2.setColor(new Color(rarColor.getRed(), rarColor.getGreen(), rarColor.getBlue(), 25));
                        g2.fillRect(itemX + 4, viewY + 6, itemW - 8, viewH - 12);
                        g2.setColor(rarColor); g2.drawRect(itemX + 4, viewY + 6, itemW - 8, viewH - 12);
                        g2.setFont(new Font("Segoe UI", Font.BOLD, 10));
                        g2.drawString(rouletteItems.get(i), itemX + 12, viewY + 40);
                    }
                }
            }
            g2.setClip(oldClip); g2.setColor(new Color(255, 30, 70)); g2.setStroke(new BasicStroke(2));
            g2.drawLine(viewX + (viewW / 2), viewY - 2, viewX + (viewW / 2), viewY + viewH + 2);

            int chanceY = viewY + viewH + 16;
            g2.setFont(new Font("Segoe UI", Font.BOLD, 11));
            g2.setColor(new Color(140, 145, 160));
            g2.drawString("CHANCE INDEX (CLICK TIER):", viewX, chanceY);

            int currentOffset = viewX + 165;
            int[] rates = {50, 30, 12, 5, 3}; 
            for (int i = 0; i < 5; i++) {
                g2.setColor(getRarityColor(i));
                String rateString = getRarityName(i) + " [" + rates[i] + "%]";
                int strW = g2.getFontMetrics().stringWidth(rateString);
                
                rarityClickZones[i] = new Rectangle(currentOffset - 4, chanceY - 12, strW + 8, 16);
                
                if (expandedRarityTier == i) {
                    g2.fillRect(currentOffset - 4, chanceY - 12, strW + 8, 16);
                    g2.setColor(Color.BLACK);
                } else {
                    g2.drawRect(currentOffset - 4, chanceY - 12, strW + 8, 16);
                }
                
                g2.drawString(rateString, currentOffset, chanceY + 1);
                currentOffset += strW + 18;
            }

            if (expandedRarityTier != -1 && !isSpinning) {
                int dropY = chanceY + 12;
                g2.setColor(new Color(18, 20, 29, 245));
                g2.fillRect(viewX, dropY, viewW, 62);
                g2.setColor(getRarityColor(expandedRarityTier));
                g2.drawRect(viewX, dropY, viewW, 62);

                g2.setFont(new Font("Segoe UI", Font.BOLD, 12));
                g2.drawString("Contents inside " + getRarityName(expandedRarityTier) + " tier:", viewX + 12, dropY + 20);

                g2.setFont(new Font("Segoe UI", Font.PLAIN, 11));
                g2.setColor(Color.LIGHT_GRAY);
                
                String[] currentPool = (shopIndex == 0) ? paddleSkins : (shopIndex == 1) ? ballSkins : allPerks;
                int[] currentRarities = (shopIndex == 0) ? paddleRarity : (shopIndex == 1) ? ballRarity : perkRarity;
                
                StringBuilder sb = new StringBuilder();
                for (int j = 0; j < currentPool.length; j++) {
                    if (currentRarities[j] == expandedRarityTier) {
                        sb.append(currentPool[j]).append("   •   ");
                    }
                }
                String poolItemsStr = sb.toString();
                if (poolItemsStr.endsWith("   •   ")) poolItemsStr = poolItemsStr.substring(0, poolItemsStr.length() - 7);
                if (poolItemsStr.isEmpty()) poolItemsStr = "None loaded for this type.";

                g2.drawString(poolItemsStr, viewX + 12, dropY + 42);
            }

            if (notificationAlpha > 0.01f && !lastDrawnItem.isEmpty()) {
                g2.setComposite(AlphaComposite.getInstance(AlphaComposite.SRC_OVER, notificationAlpha));
                g2.setColor(new Color(24, 28, 43)); g2.fillRect(40, 360, 720, 50);
                g2.setColor(lastDrawnColor); g2.drawRect(40, 360, 720, 50);
                g2.setFont(new Font("Segoe UI", Font.BOLD, 14));
                g2.drawString(lastDrawnRarityText + "    UNBOXED: " + lastDrawnItem, 60, 390);
                g2.setComposite(AlphaComposite.getInstance(AlphaComposite.SRC_OVER, 1.0f));
            }
        }

        // ---- EQUIP ----
        if (state == State.EQUIP) {
            g2.setFont(new Font("Segoe UI", Font.BOLD, 24)); g2.setColor(Color.WHITE);
            g2.drawString("INVENTORY ENGINE", 50, 45);
            String[] cats = {"P1 SKIN", "P2 SKIN", "BALL SKIN", "P1 PERK", "P2 PERK"};
            g2.setFont(new Font("Segoe UI", Font.BOLD, 12));
            for (int i = 0; i < 5; i++) {
                g2.setColor(i == equipCategory ? new Color(0, 220, 255) : Color.GRAY);
                g2.drawString(cats[i], 45 + (i * 92), 90);
            }
            List<String> currentList = unlockedPaddleSkins;
            String activeItem = p1Skin;
            if (equipCategory == 1) activeItem = p2Skin;
            if (equipCategory == 2) { currentList = unlockedBallSkins; activeItem = ballSkin; }
            if (equipCategory == 3) { currentList = unlockedPerks; activeItem = equippedP1Perk; }
            if (equipCategory == 4) { currentList = unlockedPerks; activeItem = equippedP2Perk; }
            g2.setFont(new Font("Segoe UI", Font.PLAIN, 14));
            int visibleCount = 0;
            for (int i = scrollOffset; i < currentList.size() && visibleCount < 8; i++) {
                int y = 140 + (visibleCount * 32);
                String item = currentList.get(i);
                int itemRarity = 0;
                if (equipCategory == 0 || equipCategory == 1) itemRarity = getRarityForString(paddleSkins, paddleRarity, item);
                else if (equipCategory == 2) itemRarity = getRarityForString(ballSkins, ballRarity, item);
                else itemRarity = getRarityForString(allPerks, perkRarity, item);
                if (i == equipIndex) { g2.setColor(new Color(255, 255, 255, 20)); g2.fillRect(40, y - 16, 250, 24); }
                g2.setColor(getRarityColor(itemRarity));
                g2.drawString(item + (item.equals(activeItem) ? "  [ACTIVE]" : ""), 50, y);
                visibleCount++;
            }
            if (currentList.size() > 8) {
                g2.setColor(new Color(45, 50, 65)); g2.fillRect(295, 124, 4, 250);
                g2.setColor(new Color(0, 220, 255));
                int barH = Math.max(20, 250 * 8 / currentList.size());
                int barY = 124 + (250 - barH) * scrollOffset / (currentList.size() - 8);
                g2.fillRect(295, barY, 4, barH);
            }
            int pvX = 500, pvY = 120, pvW = 250, pvH = 190;
            g2.setColor(new Color(18, 20, 29)); g2.fillRect(pvX, pvY, pvW, pvH);
            g2.setColor(new Color(45, 50, 65)); g2.drawRect(pvX, pvY, pvW, pvH);
            g2.setColor(Color.WHITE); g2.setFont(new Font("Segoe UI", Font.PLAIN, 14)); g2.drawString("PREVIEW", pvX + 15, pvY + 25);
            if (!currentList.isEmpty() && equipIndex < currentList.size()) {
                String selectedPreview = currentList.get(equipIndex);
                int previewRarity = 0;
                if (equipCategory == 0 || equipCategory == 1) previewRarity = getRarityForString(paddleSkins, paddleRarity, selectedPreview);
                else if (equipCategory == 2) previewRarity = getRarityForString(ballSkins, ballRarity, selectedPreview);
                else previewRarity = getRarityForString(allPerks, perkRarity, selectedPreview);
                g2.setFont(new Font("Segoe UI", Font.BOLD, 12));
                g2.setColor(getRarityColor(previewRarity)); g2.drawString(getRarityName(previewRarity), pvX + 15, pvY + 45);
                if (equipCategory == 0 || equipCategory == 1) drawPaddle(g2, pvX + 115, pvY + 65, selectedPreview, 85, "NONE");
                else if (equipCategory == 2) drawBall(g2, pvX + 115, pvY + 100, selectedPreview);
                else { int ph = calculateHeight(selectedPreview); drawPaddle(g2, pvX + 115, pvY + 100 - (ph/2), "WHITE", ph, selectedPreview); }
                g2.setColor(new Color(18, 20, 29)); g2.fillRect(pvX, pvY + pvH + 12, pvW, 90);
                g2.setColor(new Color(45, 50, 65)); g2.drawRect(pvX, pvY + pvH + 12, pvW, 90);
                g2.setFont(new Font("Segoe UI", Font.BOLD, 12)); g2.setColor(Color.WHITE);
                g2.drawString("Specifications:", pvX + 12, pvY + pvH + 30);
                g2.setFont(new Font("Segoe UI", Font.PLAIN, 11));
                if (equipCategory == 3 || equipCategory == 4) drawPerkDescriptions(g2, selectedPreview, pvX + 12, pvY + pvH + 50);
                else {
                    g2.setColor(new Color(140, 145, 160));
                    g2.drawString("Cosmetic Item Modification.", pvX + 12, pvY + pvH + 52);
                    g2.drawString("Does not alter core competitive parameters.", pvX + 12, pvY + pvH + 68);
                }
            }
        }
    }

    void drawPerkDescriptions(Graphics2D g2, String perk, int x, int y) {
        g2.setFont(new Font("Segoe UI", Font.PLAIN, 11));
        switch (perk) {
            case "WIND" -> { g2.setColor(new Color(0, 220, 120)); g2.drawString("+ Adds wind velocity spin vectors", x, y); g2.setColor(Color.LIGHT_GRAY); g2.drawString("• Ball trajectory alters unexpectedly", x, y+16); }
            case "BOOMERANG" -> { g2.setColor(new Color(0, 220, 120)); g2.drawString("+ Simulates a fake bounce sequence", x, y); g2.setColor(Color.GREEN); g2.drawString("• Confirmed: Reverses back towards opponent!", x, y+16); }
            case "FREEZE" -> { g2.setColor(new Color(0, 220, 120)); g2.drawString("+ Locks enemy paddle completely for 0.7s", x, y); g2.setColor(Color.LIGHT_GRAY); g2.drawString("• Triggers immediately on paddle collision", x, y+16); }
            case "SHADOW_BALL" -> { g2.setColor(new Color(0, 220, 120)); g2.drawString("+ Spawns 3 visual shadow copy balls", x, y); g2.setColor(Color.LIGHT_GRAY); g2.drawString("- Only one calculation path is physical", x, y+16); }
            case "BLACK_HOLE" -> { g2.setColor(new Color(0, 220, 120)); g2.drawString("+ Pulls tracking vectors toward center", x, y); g2.setColor(Color.LIGHT_GRAY); g2.drawString("• Warps reflection formulas permanently", x, y+16); }
            case "CHRONO_SHIFT" -> { g2.setColor(new Color(0, 220, 120)); g2.drawString("+ Slows engine execution speed by 75%", x, y); g2.setColor(Color.ORANGE); g2.drawString("• Persists for a 1.5 second window", x, y+16); }
            case "LIGHTNING_STRIKE" -> { g2.setColor(new Color(0, 220, 120)); g2.drawString("+ Ball shifts via lightning patterns", x, y); g2.setColor(Color.LIGHT_GRAY); g2.drawString("• Fast teleport micro-shifts across Y axis", x, y+16); }
            case "GRAVITY_WELL" -> { g2.setColor(new Color(0, 220, 120)); g2.drawString("+ Generates magnetic field on paddle", x, y); g2.setColor(Color.LIGHT_GRAY); g2.drawString("• Automatically catches close near-misses", x, y+16); }
            case "DUAL_PADDLE" -> { g2.setColor(new Color(0, 220, 120)); g2.drawString("+ Spawns defensive clone shield ahead", x, y); g2.setColor(Color.LIGHT_GRAY); g2.drawString("• Provides secondary reflection layering", x, y+16); }
            case "TRICKSTER" -> { g2.setColor(new Color(0, 220, 120)); g2.drawString("+ Decoy mirror ball breaks alignment", x, y); g2.setColor(Color.LIGHT_GRAY); g2.drawString("• Real physics target flashes neon pink", x, y+16); }
            case "BIG_SLOW" -> { g2.setColor(new Color(0, 220, 120)); g2.drawString("+ Massive paddle scale expansion (+60%)", x, y); g2.setColor(Color.RED); g2.drawString("- Limits active movement motor speeds", x, y+16); }
            case "SMALL_FAST" -> { g2.setColor(new Color(0, 220, 120)); g2.drawString("+ Agile and rapid tracking velocity", x, y); g2.setColor(Color.RED); g2.drawString("- Demands extreme pixel accuracy", x, y+16); }
            case "SPEED_BOOST" -> { g2.setColor(new Color(0, 220, 120)); g2.drawString("+ General speed boost across coordinates", x, y); g2.setColor(Color.LIGHT_GRAY); g2.drawString("• Flat +30% motor speed bonus", x, y+16); }
            case "SHRINK" -> { g2.setColor(new Color(0, 220, 120)); g2.drawString("+ Yields x2 match victory coin payouts", x, y); g2.setColor(Color.RED); g2.drawString("- Minimizes paddle height footprint", x, y+16); }
            case "MAGNET" -> { g2.setColor(new Color(0, 220, 120)); g2.drawString("+ Trajectory fields drag ball to center", x, y); g2.setColor(Color.LIGHT_GRAY); g2.drawString("• Eases interception window timing", x, y+16); }
            case "SHIELD" -> { g2.setColor(new Color(0, 220, 120)); g2.drawString("+ Blocks one goal scoring shot", x, y); g2.setColor(Color.RED); g2.drawString("- Dissolves instantly upon deployment", x, y+16); }
            case "INSTA_KILL" -> { g2.setColor(new Color(0, 220, 120)); g2.drawString("+ Instantly boosts velocity calculation", x, y); g2.setColor(Color.LIGHT_GRAY); g2.drawString("• Offensive spike smash modifier", x, y+16); }
            case "GOD_MODE" -> { g2.setColor(new Color(0, 220, 120)); g2.drawString("+ Gigantic block wall barrier (220px)", x, y); g2.setColor(Color.LIGHT_GRAY); g2.drawString("• Nearly impossible to shoot past", x, y+16); }
            default -> { g2.setColor(Color.LIGHT_GRAY); g2.drawString("Standard parameters. No active perks.", x, y); }
        }
    }

    int getRarityForString(String[] items, int[] rarities, String name) {
        for(int i=0; i<items.length; i++) if(items[i].equals(name)) return rarities[i]; return 0;
    }

    void drawShopCase(Graphics2D g2, int x, int y, String title, String price, String desc, boolean active) {
        g2.setColor(active ? new Color(24, 28, 43) : new Color(16, 17, 26)); g2.fillRect(x, y, 220, 90);
        g2.setColor(active ? new Color(0, 220, 255) : new Color(45, 50, 65));
        g2.setStroke(new BasicStroke(active ? 2 : 1)); g2.drawRect(x, y, 220, 90);
        g2.setColor(Color.WHITE); g2.setFont(new Font("Segoe UI", Font.BOLD, 15)); g2.drawString(title, x + 15, y + 25);
        g2.setColor(new Color(255, 180, 0)); g2.drawString(price, x + 15, y + 50);
        g2.setFont(new Font("Segoe UI", Font.PLAIN, 11)); g2.setColor(new Color(130, 135, 155)); g2.drawString(desc, x + 15, y + 72);
    }

    void drawBall(Graphics2D g2, int x, int y, String skin) {
        switch (skin) {
            case "BLUE" -> g2.setColor(new Color(0, 140, 255));
            case "RED" -> g2.setColor(new Color(255, 50, 80));
            case "ORANGE" -> g2.setColor(Color.ORANGE);
            case "MAGMA" -> g2.setPaint(new GradientPaint(x, y, Color.RED, x+ballSize, y+ballSize, Color.ORANGE));
            case "GLOW" -> { g2.setColor(new Color(0, 255, 200, 50)); g2.fillOval(x-3, y-3, ballSize+6, ballSize+6); g2.setColor(Color.CYAN); }
            case "PLASMA" -> g2.setColor(Color.getHSBColor(0.75f, 0.8f, (float)(Math.sin(animTick*0.12)*0.2+0.8)));
            case "DISCO" -> g2.setColor(Color.getHSBColor((animTick*3%360)/360f, 0.9f, 1f));
            case "CHROME" -> g2.setPaint(new GradientPaint(x, y, Color.WHITE, x+ballSize, y+ballSize, Color.DARK_GRAY));
            case "METEOR" -> g2.setPaint(new GradientPaint(x, y, Color.ORANGE, x+ballSize, y+ballSize, new Color(255, 30, 0)));
            case "VOID" -> g2.setPaint(new GradientPaint(x, y, new Color(130, 0, 255), x+ballSize, y+ballSize, Color.BLACK));
            case "NEBULOUS" -> g2.setPaint(new GradientPaint(x, y, Color.MAGENTA, x+(int)(uiGlowIndex*ballSize), y, Color.CYAN));
            case "SINGULARITY" -> { g2.setColor(Color.WHITE); g2.drawOval(x-2, y-2, ballSize+4, ballSize+4); g2.setColor(Color.BLACK); }
            default -> g2.setColor(Color.WHITE);
        }
        g2.fillOval(x, y, ballSize, ballSize);
    }

    void drawPaddle(Graphics2D g2, int x, int y, String skin, int height, String perk) {
        if (perk.equals("GHOST")) g2.setComposite(AlphaComposite.getInstance(AlphaComposite.SRC_OVER, 0.35f));
        switch (skin) {
            case "RED" -> g2.setColor(new Color(255, 40, 70));
            case "BLUE" -> g2.setColor(new Color(0, 150, 255));
            case "GREEN" -> g2.setColor(new Color(0, 220, 120));
            case "ZEBRA" -> {
                g2.setColor(Color.BLACK); g2.fillRect(x, y, pWidth, height); g2.setColor(Color.WHITE);
                for (int i = 0; i < height; i += 14) g2.fillRect(x, y + i, pWidth, 5);
                g2.setComposite(AlphaComposite.getInstance(AlphaComposite.SRC_OVER, 1.0f)); return;
            }
            case "LAVA" -> g2.setPaint(new GradientPaint(x, y, Color.RED, x+pWidth, y+(height/(float)(Math.sin(animTick*0.06)+1.6)), Color.ORANGE));
            case "NEON" -> {
                g2.setColor(new Color(255, 0, 120, 60)); g2.fillRect(x-2, y-2, pWidth+4, height+4);
                g2.setColor(Color.CYAN); g2.fillRect(x, y, pWidth, height);
                g2.setComposite(AlphaComposite.getInstance(AlphaComposite.SRC_OVER, 1.0f)); return;
            }
            case "COSMOS" -> {
                g2.setColor(new Color(24, 15, 45)); g2.fillRect(x, y, pWidth, height); g2.setColor(Color.WHITE);
                if(animTick%16 < 8) g2.fillRect(x+3, y+height/4, 2, 2); return;
            }
            case "RAINBOW" -> g2.setColor(Color.getHSBColor(((animTick+y)%360)/360f, 0.85f, 1f));
            case "MATRIX" -> {
                g2.setColor(Color.BLACK); g2.fillRect(x, y, pWidth, height); g2.setColor(new Color(30, 255, 70));
                g2.setFont(new Font("Courier New", Font.BOLD, 9)); int codeOffset = (animTick/6)%10;
                for(int i=4; i<height; i+=10) g2.drawString(String.valueOf((i+codeOffset)%2), x+1, y+i);
                g2.setComposite(AlphaComposite.getInstance(AlphaComposite.SRC_OVER, 1.0f)); return;
            }
            case "GLITCH_SABER" -> {
                g2.setColor(new Color(255, 0, 200, (int)(100+uiGlowIndex*150))); g2.fillRect(x-3, y, pWidth+6, height);
                g2.setColor(Color.WHITE); g2.fillRect(x, y, pWidth, height); return;
            }
            case "GOLD_ROYAL" -> {
                g2.setPaint(new GradientPaint(x, y, new Color(255, 220, 60), x+pWidth, y+height, new Color(180, 130, 10)));
                g2.fillRect(x, y, pWidth, height); return;
            }
            case "CYBER_PULSE" -> {
                g2.setColor(Color.BLACK); g2.fillRect(x, y, pWidth, height);
                g2.setColor(Color.getHSBColor(0.55f, 1.0f, (float)(uiGlowIndex*0.5+0.5)));
                g2.drawRect(x, y, pWidth, height); return;
            }
            case "SUPERNOVA" -> {
                g2.setPaint(new GradientPaint(x, y+(int)(uiGlowIndex*height), Color.YELLOW, x+pWidth, y, Color.PINK));
                g2.fillRect(x, y, pWidth, height); return;
            }
            default -> g2.setColor(Color.WHITE);
        }
        g2.fillRect(x, y, pWidth, height);
        g2.setComposite(AlphaComposite.getInstance(AlphaComposite.SRC_OVER, 1.0f));
    }

    public static void main(String[] args) {
        JFrame f = new JFrame("Pong Ultimate // Cyber Edition");
        game g = new game(); f.add(g); f.pack();
        f.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        f.setLocationRelativeTo(null); f.setVisible(true);
    }
}
