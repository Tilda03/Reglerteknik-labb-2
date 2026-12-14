


%n = length(w_list);

%w = 8;

%u = GetSine(w);
%[y, t, vel] = OpenControl(u);
%y_est = EstSine(y, t, w);

% plotta
%figure(); 
%plot(t, u, t, y_est);
%xlabel('Tid (s)'); 
%ylabel('Sp¨anning (V) / Vinkel (rad)');
%legend('Insignal u', 'Estimerad utsignal y');
%title(sprintf('\\omega = %.2f rad/s', w));

w_list = [0.2 0.7 1.2 1.44 2 4 6 8];
belopp = [1.843 0.5567 0.2733 0.2035 0.1174 0.0334 0.0180 0.0068];
arg_deg = [98.03 126.4 139.3 148.6 154.8 160.5 180.6 172.0];

arg = -arg_deg*pi/180;

z = belopp .* exp(1i*arg);
G = frd(z, w_list);
[mag, phase] = bode(G, 1.44);

K = 2.407;
T_D = 1.418;
beta = 0.24;
gamma = 0;
T_I = 6.94;

s = tf('s');
F_lead = K * (T_D*s + 1)/(beta * T_D * s + 1);
F_lag = (T_I * s + 1)/(T_I * s + gamma);
F = F_lead * F_lag;

Transfer_function = G * F;


%r = GetStep(-0.2, 5, 45);
%[y, t, vel, u] = FeedbackControl(F, r);
%figure();
%plot(t, r, t, y);
%xlabel('Tid (s)'); 
%ylabel('Position (rad)');
%legend('Insignal r', 'Utsignal y');


%margin(G * F);
%nyquist(Transfer_function);
%nyquistplot(Transfer_function);
Gc = feedback(Transfer_function, 1);
figure();
bode(Gc);
%figure; bode(G); grid on

