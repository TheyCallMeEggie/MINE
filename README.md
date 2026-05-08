# MINE
import pygame
import random

# --- Configuration & Constants ---
SCREEN_WIDTH = 800
SCREEN_HEIGHT = 600
PLAYER_SIZE = 40
SPEED = 5
FPS = 60

# Colors
WHITE = (255, 255, 255)
BLUE  = (0, 100, 255)
RED   = (255, 50, 50)
BLACK = (0, 0, 0)

def main():
    pygame.init()
    screen = pygame.display.set_mode((SCREEN_WIDTH, SCREEN_HEIGHT))
    pygame.display.set_caption("Simple Tag - P1 (WASD) vs P2 (Arrows)")
    clock = pygame.time.Clock()
    font = pygame.font.SysFont("Arial", 24, bold=True)

    # Player Setup (Rectangles handle position and collisions)
    player1 = pygame.Rect(100, 250, PLAYER_SIZE, PLAYER_SIZE)
    player2 = pygame.Rect(650, 250, PLAYER_SIZE, PLAYER_SIZE)

    # Game State: who is "It"? (0 = Player 1, 1 = Player 2)
    it_index = random.randint(0, 1)
    
    # Cooldown to prevent instant "back-tagging"
    tag_cooldown = 0 

    running = True
    while running:
        # 1. Event Handling
        for event in pygame.event.get():
            if event.type == pygame.QUIT:
                running = False

        # 2. Movement Logic
        keys = pygame.key.get_pressed()
        
        # Player 1 Movement (WASD)
        if keys[pygame.K_a] and player1.left > 0:           player1.x -= SPEED
        if keys[pygame.K_d] and player1.right < SCREEN_WIDTH:  player1.x += SPEED
        if keys[pygame.K_w] and player1.top > 0:            player1.y -= SPEED
        if keys[pygame.K_s] and player1.bottom < SCREEN_HEIGHT: player1.y += SPEED

        # Player 2 Movement (Arrows)
        if keys[pygame.K_LEFT] and player2.left > 0:          player2.x -= SPEED
        if keys[pygame.K_RIGHT] and player2.right < SCREEN_WIDTH: player2.x += SPEED
        if keys[pygame.K_UP] and player2.top > 0:             player2.y -= SPEED
        if keys[pygame.K_DOWN] and player2.bottom < SCREEN_HEIGHT: player2.y += SPEED

        # 3. Collision & Tag Logic
        if tag_cooldown > 0:
            tag_cooldown -= 1
        
        if player1.colliderect(player2) and tag_cooldown == 0:
            # Switch who is "It"
            it_index = 1 - it_index
            # Set a 1-second cooldown (60 frames) so they can separate
            tag_cooldown = 60 

        # 4. Drawing
        screen.fill(WHITE)

        # Draw Players
        pygame.draw.rect(screen, BLUE, player1)
        pygame.draw.rect(screen, RED, player2)

        # Draw "IT" Indicator
        it_label = font.render("YOU ARE IT!", True, BLACK)
        if it_index == 0:
            screen.blit(it_label, (player1.x - 10, player1.y - 30))
        else:
            screen.blit(it_label, (player2.x - 10, player2.y - 30))

        # Instructions
        instr = font.render("P1: WASD | P2: Arrows", True, (150, 150, 150))
        screen.blit(instr, (10, SCREEN_HEIGHT - 30))

        pygame.display.flip()
        clock.tick(FPS)

    pygame.quit()
if __name__ == "__main__":
    main()
