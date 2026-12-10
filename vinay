import pygame
import random
import sys

# Initialize Pygame
pygame.init()

# Screen settings
WIDTH, HEIGHT = 500, 700
screen = pygame.display.set_mode((WIDTH, HEIGHT))
pygame.display.set_caption("Highway Dodger")
clock = pygame.time.Clock()

# Colors
ASPHALT = (45, 48, 55)
GRASS = (34, 139, 34)
WHITE = (245, 245, 245)
YELLOW = (255, 210, 0)
PLAYER_COLOR = (220, 40, 40)
ENEMY_COLORS = [(30, 144, 255), (255, 140, 0), (150, 50, 200), (0, 200, 150)]
TEXT_BG = (20, 20, 25)

# Road layout
ROAD_MARGIN = 70
ROAD_WIDTH = WIDTH - (ROAD_MARGIN * 2)
LANE_WIDTH = ROAD_WIDTH // 3
LANES = [
    ROAD_MARGIN + LANE_WIDTH * 0 + (LANE_WIDTH - 50) // 2,
    ROAD_MARGIN + LANE_WIDTH * 1 + (LANE_WIDTH - 50) // 2,
    ROAD_MARGIN + LANE_WIDTH * 2 + (LANE_WIDTH - 50) // 2,
]

# Fonts
font_large = pygame.font.SysFont("Arial", 42, bold=True)
font_medium = pygame.font.SysFont("Arial", 24, bold=True)


def draw_car(surface, x, y, width, height, color, is_player=False):
    # Main body
    pygame.draw.rect(surface, color, (x, y, width, height), border_radius=8)
    # Windshield & rear window
    windshield_y = y + 18 if is_player else y + height - 36
    rear_y = y + height - 26 if is_player else y + 12
    pygame.draw.rect(surface, (20, 25, 30), (x + 6, windshield_y, width - 12, 18), border_radius=4)
    pygame.draw.rect(surface, (20, 25, 30), (x + 8, rear_y, width - 16, 12), border_radius=3)
    # Headlights
    light_y = y + 2 if is_player else y + height - 6
    light_color = YELLOW if is_player else (255, 60, 60)
    pygame.draw.rect(surface, light_color, (x + 6, light_y, 10, 5), border_radius=2)
    pygame.draw.rect(surface, light_color, (x + width - 16, light_y, 10, 5), border_radius=2)


def draw_road(line_offset):
    screen.fill(GRASS)
    # Asphalt
    pygame.draw.rect(screen, ASPHALT, (ROAD_MARGIN, 0, ROAD_WIDTH, HEIGHT))
    # Road edges
    pygame.draw.rect(screen, WHITE, (ROAD_MARGIN - 5, 0, 5, HEIGHT))
    pygame.draw.rect(screen, WHITE, (WIDTH - ROAD_MARGIN, 0, 5, HEIGHT))

    # Dashed lane dividers
    for lane_idx in [1, 2]:
        x = ROAD_MARGIN + LANE_WIDTH * lane_idx - 2
        for y in range(-40, HEIGHT, 80):
            pygame.draw.rect(screen, YELLOW, (x, y + line_offset, 4, 40))


def game_loop():
    car_w, car_h = 50, 90
    player_x = WIDTH // 2 - car_w // 2
    player_y = HEIGHT - car_h - 30
    player_speed = 7

    enemies = []
    spawn_timer = 0
    base_speed = 6
    score = 0
    line_offset = 0
    game_over = False

    while True:
        clock.tick(60)  # 60 FPS

        for event in pygame.event.get():
            if event.type == pygame.QUIT:
                pygame.quit()
                sys.exit()
            if game_over and event.type == pygame.KEYDOWN and event.key == pygame.K_r:
                return  # Restart game

        if not game_over:
            # Controls
            keys = pygame.key.get_pressed()
            if (keys[pygame.K_LEFT] or keys[pygame.K_a]) and player_x > ROAD_MARGIN + 5:
                player_x -= player_speed
            if (keys[pygame.K_RIGHT] or keys[pygame.K_d]) and player_x < WIDTH - ROAD_MARGIN - car_w - 5:
                player_x += player_speed

            # Scroll road markings
            current_speed = base_speed + (score // 5)
            line_offset = (line_offset + current_speed) % 80

            # Spawn enemy traffic
            spawn_timer += 1
            spawn_delay = max(28, 65 - score)
            if spawn_timer >= spawn_delay:
                spawn_timer = 0
                lane_x = random.choice(LANES)
                color = random.choice(ENEMY_COLORS)
                enemies.append([lane_x, -car_h, color])

            # Update enemies & check collisions
            player_rect = pygame.Rect(player_x + 4, player_y + 4, car_w - 8, car_h - 8)
            for enemy in enemies[:]:
                enemy[1] += current_speed
                enemy_rect = pygame.Rect(enemy[0] + 4, enemy[1] + 4, car_w - 8, car_h - 8)

                if player_rect.colliderect(enemy_rect):
                    game_over = True

                if enemy[1] > HEIGHT:
                    enemies.remove(enemy)
                    score += 1

        # Render everything
        draw_road(line_offset)
        draw_car(screen, player_x, player_y, car_w, car_h, PLAYER_COLOR, is_player=True)
        for ex, ey, ecolor in enemies:
            draw_car(screen, ex, ey, car_w, car_h, ecolor, is_player=False)

        # Score HUD
        score_text = font_medium.render(f"Score: {score}", True, WHITE)
        screen.blit(score_text, (15, 15))

        if game_over:
            overlay = pygame.Surface((WIDTH, HEIGHT), pygame.SRCALPHA)
            overlay.fill((0, 0, 0, 160))
            screen.blit(overlay, (0, 0))

            over_text = font_large.render("CRASHED!", True, (255, 80, 80))
            final_score = font_medium.render(f"Final Score: {score}", True, WHITE)
            restart_text = font_medium.render("Press 'R' to Restart", True, YELLOW)

            screen.blit(over_text, (WIDTH // 2 - over_text.get_width() // 2, HEIGHT // 2 - 70))
            screen.blit(final_score, (WIDTH // 2 - final_score.get_width() // 2, HEIGHT // 2 - 10))
            screen.blit(restart_text, (WIDTH // 2 - restart_text.get_width() // 2, HEIGHT // 2 + 40))

        pygame.display.flip()


if __name__ == "__main__":
    while True:
        game_loop()
