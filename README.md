import streamlit as st
import cv2
import mediapipe as mp
import random
import time

st.header("✊ ✋ ✌ Rock Paper Scissors Game",divider='rainbow')

mp_hands = mp.solutions.hands
hands = mp_hands.Hands(max_num_hands=1)
mp_draw = mp.solutions.drawing_utils

def detect_gesture(frame):
    frame_rgb = cv2.cvtColor(frame, cv2.COLOR_BGR2RGB)
    result = hands.process(frame_rgb)

    if result.multi_hand_landmarks:
        hand = result.multi_hand_landmarks[0]
        mp_draw.draw_landmarks(frame, hand, mp_hands.HAND_CONNECTIONS)

        lm = hand.landmark
        finger_tips = [lm[8], lm[12], lm[16], lm[20]]  
        count = sum([1 for tip in finger_tips if tip.y < lm[6].y])

        if count == 0:
            return "Rock"
        elif count >= 4:
            return "Paper"
        elif count == 2:
            return "Scissors"
    return None

# Placeholder for video
placeholder = st.empty()

if st.button("Start Game"):
    cap = cv2.VideoCapture(0)
    gesture = None
    start = time.time()

    while time.time() - start < 3: 
        ret, frame = cap.read()
        if not ret:
            st.error("Camera not found!")
            break

        gesture = detect_gesture(frame)
        frame = cv2.cvtColor(frame, cv2.COLOR_BGR2RGB)
        placeholder.image(frame, channels="RGB")

    cap.release()

    if gesture:
        computer = random.choice(["Rock", "Paper", "Scissors"])
        st.write(f"🤖 Computer chose: **{computer}**")
        st.write(f"✋ You showed: **{gesture}**")

        if gesture == computer:
            st.success("It's a Tie!")
        elif (gesture=="Rock" and computer=="Scissors") or \
             (gesture=="Paper" and computer=="Rock") or \
             (gesture=="Scissors" and computer=="Paper"):
            st.success("🎉 You Win!")
        else:
            st.error("❌ You Lose!")
    else:
        st.warning("No hand detected. Try again!")
