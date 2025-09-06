# BitDogLab V7 - PWM + PROBE + OLED (versão sem barra do duty)
# Joystick: X=GPIO27 (freq), Y=GPIO26 (duty)
# Botões: A=GPIO5 (GERADOR), B=GPIO6 (PROBE), C=GPIO10 (HOLD)
# Ligação física: GPIO0 -> GPIO1


from machine import Pin, PWM, ADC, I2C
import rp2, time
from array import array


# ---------------- CONFIG ----------------
PWM_MIN, PWM_MAX = 50, 20000
SMPL_RATE = 1_000_000
CAPT_MS = 3
HOLD_DB = 180
UI_UPD = 200


# ---------------- PWM SETUP ----------------
pwm_out = PWM(Pin(0))
pwm_out.freq(1000)
pwm_out.duty_u16(32768)


# ---------------- JOYSTICK ----------------
jx, jy = ADC(27), ADC(26)


def norm(adc_val):
    return min(1, max(0, adc_val/65535))


def map_range(v, lo, hi):
    return lo + v*(hi-lo)


# ---------------- BOTÕES ----------------
btnA, btnB, btnC = Pin(5, Pin.IN, Pin.PULL_UP), Pin(6, Pin.IN, Pin.PULL_UP), Pin(10, Pin.IN, Pin.PULL_UP)


mode_probe = False
hold_state = False
last_c = 1
last_c_t = time.ticks_ms()


# ---------------- OLED ----------------
disp, disp_ok, W, H = None, False, 128, 64
def init_display():
    global disp, disp_ok, W, H
    try:
        i2c = I2C(1, scl=Pin(3), sda=Pin(2))
        try:
            import ssd1306
            disp = ssd1306.SSD1306_I2C(128, 64, i2c)
            W, H = 128, 64
            disp_ok = True
        except:
            import sh1107
            disp = sh1107.SH1107_I2C(128, 128, i2c)
            W, H = 128, 128
            disp_ok = True
    except:
        pass
init_display()


def show_screen(txt, f, d, note=""):
    if not disp_ok: return
    disp.fill(0)
    disp.text("PWM/PIO BitDog", 0, 0)
    if hold_state:
        disp.text("[HOLD]", W-48, 0)
    disp.text("Modo: " + txt, 0, 16)
    disp.text("Freq: {:5d}Hz".format(int(f)), 0, 32)
    disp.text("Duty: {:4.1f}%".format(d), 0, 48)
    if note:
        disp.text(note, 0, H-12)
    disp.show()


# ---------------- PIO SAMPLER ----------------
@rp2.asm_pio(in_shiftdir=rp2.PIO.SHIFT_LEFT, autopush=True, push_thresh=32)
def sampler():
    label("loop")
    in_(pins, 1)
    jmp("loop")


sm = rp2.StateMachine(0, sampler, freq=SMPL_RATE*2, in_base=Pin(1))


def count_bits(v):
    c=0
    while v:
        v &= v-1
        c+=1
    return c


def capture(n):
    words = (n+31)//32
    buf = array('I', [0]*words)
    sm.active(0); sm.restart()
    while sm.rx_fifo(): sm.get()
    sm.active(1)
    for i in range(words):
        buf[i] = sm.get()
    sm.active(0)


    ones, transitions, rises, last_rise, idx = 0,0,0,None,0
    period_sum = 0


    for w in buf:
        for i in range(32):
            bit = (w>>(31-i))&1
            if idx<n:
                ones += bit
                if idx>0 and bit != prev:
                    transitions += 1
                    if prev==0 and bit==1:
                        if last_rise is not None:
                            period_sum += idx-last_rise
                            rises+=1
                        last_rise = idx
            prev = bit
            idx+=1


    duty = (ones*100)/n
    if rises>0 and period_sum>0:
        return SMPL_RATE/(period_sum/rises), duty, True
    cyc = transitions/2
    if cyc>0:
        return cyc*(SMPL_RATE/n), duty, True
    return 0.0, duty, False


# ---------------- MAIN LOOP ----------------
samples = int(SMPL_RATE*(CAPT_MS/1000))
if samples<256: samples=256


freq_now, duty_now = 1000, 50


print("Rodando. A=GERADOR, B=PROBE, C=HOLD.")


last_ui, last_disp = time.ticks_ms(), time.ticks_ms()


while True:
    # HOLD
    now = time.ticks_ms()
    c = btnC.value()
    if last_c==1 and c==0 and time.ticks_diff(now,last_c_t)>HOLD_DB:
        hold_state = not hold_state
        last_c_t = now
    last_c=c


    # PWM update
    if not hold_state:
        x,y = norm(jx.read_u16()), norm(jy.read_u16())
        freq_now = int(map_range(x, PWM_MIN, PWM_MAX))
        duty_now = (1-y)*100
    pwm_out.freq(freq_now)
    pwm_out.duty_u16(int((duty_now/100)*65535))


    # UI update
    if time.ticks_diff(now,last_ui)>100:
        if btnA.value()==0: mode_probe=False
        if btnB.value()==0: mode_probe=True
        last_ui=now


    if time.ticks_diff(now,last_disp)>UI_UPD:
        if mode_probe:
            f,d,ok = capture(samples)
            show_screen("PROBE", f, d, "" if ok else "Poucos ciclos")
        else:
            show_screen("GERADOR", freq_now, duty_now)
        last_disp=now


    time.sleep_ms(2)
# BitDogLab V7 - PWM + PROBE + OLED (versão sem barra do duty)
# Joystick: X=GPIO27 (freq), Y=GPIO26 (duty)
# Botões: A=GPIO5 (GERADOR), B=GPIO6 (PROBE), C=GPIO10 (HOLD)
# Ligação física: GPIO0 -> GPIO1


from machine import Pin, PWM, ADC, I2C
import rp2, time
from array import array


# ---------------- CONFIG ----------------
PWM_MIN, PWM_MAX = 50, 20000
SMPL_RATE = 1_000_000
CAPT_MS = 3
HOLD_DB = 180
UI_UPD = 200


# ---------------- PWM SETUP ----------------
pwm_out = PWM(Pin(0))
pwm_out.freq(1000)
pwm_out.duty_u16(32768)


# ---------------- JOYSTICK ----------------
jx, jy = ADC(27), ADC(26)


def norm(adc_val):
    return min(1, max(0, adc_val/65535))


def map_range(v, lo, hi):
    return lo + v*(hi-lo)


# ---------------- BOTÕES ----------------
btnA, btnB, btnC = Pin(5, Pin.IN, Pin.PULL_UP), Pin(6, Pin.IN, Pin.PULL_UP), Pin(10, Pin.IN, Pin.PULL_UP)


mode_probe = False
hold_state = False
last_c = 1
last_c_t = time.ticks_ms()


# ---------------- OLED ----------------
disp, disp_ok, W, H = None, False, 128, 64
def init_display():
    global disp, disp_ok, W, H
    try:
        i2c = I2C(1, scl=Pin(3), sda=Pin(2))
        try:
            import ssd1306
            disp = ssd1306.SSD1306_I2C(128, 64, i2c)
            W, H = 128, 64
            disp_ok = True
        except:
            import sh1107
            disp = sh1107.SH1107_I2C(128, 128, i2c)
            W, H = 128, 128
            disp_ok = True
    except:
        pass
init_display()


def show_screen(txt, f, d, note=""):
    if not disp_ok: return
    disp.fill(0)
    disp.text("PWM/PIO BitDog", 0, 0)
    if hold_state:
        disp.text("[HOLD]", W-48, 0)
    disp.text("Modo: " + txt, 0, 16)
    disp.text("Freq: {:5d}Hz".format(int(f)), 0, 32)
    disp.text("Duty: {:4.1f}%".format(d), 0, 48)
    if note:
        disp.text(note, 0, H-12)
    disp.show()


# ---------------- PIO SAMPLER ----------------
@rp2.asm_pio(in_shiftdir=rp2.PIO.SHIFT_LEFT, autopush=True, push_thresh=32)
def sampler():
    label("loop")
    in_(pins, 1)
    jmp("loop")


sm = rp2.StateMachine(0, sampler, freq=SMPL_RATE*2, in_base=Pin(1))


def count_bits(v):
    c=0
    while v:
        v &= v-1
        c+=1
    return c


def capture(n):
    words = (n+31)//32
    buf = array('I', [0]*words)
    sm.active(0); sm.restart()
    while sm.rx_fifo(): sm.get()
    sm.active(1)
    for i in range(words):
        buf[i] = sm.get()
    sm.active(0)


    ones, transitions, rises, last_rise, idx = 0,0,0,None,0
    period_sum = 0


    for w in buf:
        for i in range(32):
            bit = (w>>(31-i))&1
            if idx<n:
                ones += bit
                if idx>0 and bit != prev:
                    transitions += 1
                    if prev==0 and bit==1:
                        if last_rise is not None:
                            period_sum += idx-last_rise
                            rises+=1
                        last_rise = idx
            prev = bit
            idx+=1


    duty = (ones*100)/n
    if rises>0 and period_sum>0:
        return SMPL_RATE/(period_sum/rises), duty, True
    cyc = transitions/2
    if cyc>0:
        return cyc*(SMPL_RATE/n), duty, True
    return 0.0, duty, False


# ---------------- MAIN LOOP ----------------
samples = int(SMPL_RATE*(CAPT_MS/1000))
if samples<256: samples=256


freq_now, duty_now = 1000, 50


print("Rodando. A=GERADOR, B=PROBE, C=HOLD.")


last_ui, last_disp = time.ticks_ms(), time.ticks_ms()


while True:
    # HOLD
    now = time.ticks_ms()
    c = btnC.value()
    if last_c==1 and c==0 and time.ticks_diff(now,last_c_t)>HOLD_DB:
        hold_state = not hold_state
        last_c_t = now
    last_c=c


    # PWM update
    if not hold_state:
        x,y = norm(jx.read_u16()), norm(jy.read_u16())
        freq_now = int(map_range(x, PWM_MIN, PWM_MAX))
        duty_now = (1-y)*100
    pwm_out.freq(freq_now)
    pwm_out.duty_u16(int((duty_now/100)*65535))


    # UI update
    if time.ticks_diff(now,last_ui)>100:
        if btnA.value()==0: mode_probe=False
        if btnB.value()==0: mode_probe=True
        last_ui=now


    if time.ticks_diff(now,last_disp)>UI_UPD:
        if mode_probe:
            f,d,ok = capture(samples)
            show_screen("PROBE", f, d, "" if ok else "Poucos ciclos")
        else:
            show_screen("GERADOR", freq_now, duty_now)
        last_disp=now


    time.sleep_ms(2)
