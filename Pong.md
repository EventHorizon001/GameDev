import pygame, sys, random, time

pygame.init()
clock=pygame.time.Clock()

screen_width=1000
screen_height=500
screen=pygame.display.set_mode((screen_width,screen_height))
pygame.display.set_caption('Pong')
ball=pygame.Rect(screen_width/2 - 6,screen_height/2 - 6, 12 , 12)
player=pygame.Rect(10 ,screen_height/2 - 25 , 10 , 50)
opponent=pygame.Rect(screen_width - 20 ,screen_height/2 - 25, 10 , 50)

grey=(52,52,52)
light_grey=(200,200,200)

ball_speed_x=0
ball_speed_y=0

player_speed=0

opponent_speed=5

font = pygame.font.Font(None,50)
text = font.render('Press Space To Play',True,(255,255,255))
text_rect = text.get_rect(center=(500,100))
Flag = True

def restart():
    global Flag, ball, ball_speed_x, ball_speed_y, player_speed, opponent_speed
    Flag = True
    ball_speed_y = 0
    ball_speed_x = 0
    player.center=(10,screen_height/2)
    player_speed = 0
    ball.center=(screen_width/2,screen_height/2)
    time.sleep(1)

def ball_animation():
    global ball_speed_x,ball_speed_y,player_speed,opponent_speed
    ball.x += ball_speed_x
    ball.y += ball_speed_y

    if ball.right >= screen_width or ball.left <= 0:
        restart()

    if ball.bottom >= screen_height or ball.top <= 0:
        ball_speed_y*=-1

    if ball.colliderect(player) or ball.colliderect(opponent):
        ball_speed_x*=-1

def player_animation():
    global player_speed
    player.y += player_speed
    if player.top <= 0:
        player.top=0
    if player.bottom >=screen_height:
        player.bottom=screen_height

def opponent_animation():
    global opponent_speed
    if opponent.top > ball.y:
        opponent.top -= opponent_speed
    if opponent.bottom < ball.y:
        opponent.bottom += opponent_speed
    if opponent.top <= 0:
        opponent.top = 0
    if opponent.bottom >= screen_height:
        opponent.bottom = screen_height

while True:
    for event in pygame.event.get():
        if event.type==pygame.QUIT:
            pygame.quit()
            sys.exit()
        if event.type == pygame.KEYDOWN:
            if event.key == pygame.K_SPACE and Flag == True:
                Flag = False
                ball_speed_y=5*random.choice((1,-1))
                ball_speed_x=5*random.choice((1,-1))
            if event.key == pygame.K_DOWN and Flag == False:
                player_speed += 4
            if event.key == pygame.K_UP and Flag == False:
                player_speed -= 4
        if event.type == pygame.KEYUP:
            if event.key == pygame.K_DOWN and Flag == False:
                player_speed -= 4
            if event.key == pygame.K_UP and Flag == False:
                player_speed += 4


    screen.fill(grey)
    pygame.draw.rect(screen, light_grey, player)
    pygame.draw.rect(screen, light_grey, opponent)
    pygame.draw.ellipse(screen, light_grey, ball)
    pygame.draw.aaline(screen,light_grey,(screen_width/2,0),(screen_width/2,screen_height))

    if Flag == False:
        ball_animation()
        player_animation()
        opponent_animation()


    if Flag and pygame.time.get_ticks() % 1000 < 500:
        screen.blit(text, text_rect)

    pygame.display.flip()
    clock.tick(60)

