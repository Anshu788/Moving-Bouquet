# Moving-Bouquet
A moving bouquet and show the love and affection and love of your partner
import numpy as np
from numpy import sin, cos, pi, clip, sqrt, exp

C = ['#ff4d88', '#ffe8c8', '#c22e68']
GOLD, SNOW = '#ffc777', '#fff3e0'

def turn(x, y, z, a, e=0):
    x, z = x*cos(e) + z*sin(e), z*cos(e) - x*sin(e)
    return (x*cos(a) - y*sin(a),
            x*sin(a) + y*cos(a), z)

def shape(bloom=1):           # every grid point = a light
    s, q = np.mgrid[0:1:24j, -1:1:21j]
    out = []
    for k in range(10):                       # roses
        a, e = 2.4*k - 1.2, .74*sqrt(k/10)
        size = 1.12 - .035*k
        for j in range(24):                   # petals
            f = j / 24
            R = (.04 + .36*f*bloom) * (.4 + .6*s**.6)
            R = R + .17*f*bloom*s**5
            R = R + .02*f*s**4*cos(9*q + j)
            z = (.56 - .2*f)*s*(1 - .24*abs(q)**1.6)
            z = z - .14*f - .1*f*bloom*s**7
            t = 2.4*j + q*(1.05 - .25*f)
            p = (size*R*cos(t), size*R*sin(t),
                 1.85 + size*z)
            out.append((*turn(*p, a, e), C[k % 2]))
    for k in range(16):                       # leaves
        w = .13 * sin(pi*s**.8)
        p = turn(.5*s, q*w, 1.75 + .35*s - .1*abs(q),
                 k)
        out.append((*turn(*p, 2.4*k, .55 + .02*k), GOLD))
    m, c = np.mgrid[0:1:7j, 0:2*pi:7j]
    for k in range(260):                      # tiny blossoms
        g = k // 10
        p = (.13*sin(4*k), .13*cos(7*k), 2.3 + .13*sin(9*k))
        r = .016 * sin(pi*m)
        p = p[0] + r*cos(c), p[1] + r*sin(c), p[2] + .035*m
        out.append((*turn(*p, 2.4*g + .7,
                          .92*sqrt(g/26)), SNOW))
    h, c = np.mgrid[-1:1:120j, 0:2*pi:150j]  # paper
    r = .09 + 1.12*clip(h, 0, 1) + .36*clip(-h, 0, 1)
    lip = 1.22 - .5*exp(-4*(1 + sin(c)))
    z = np.where(h > 0, h*lip, 1.15*h)
    r = r * (1 + .05*abs(h)*cos(16*c))
    out.append((r*cos(c), r*sin(c), z, C[2]))
    t, w = np.mgrid[0:2*pi:150j, -1:1:13j]    # bow
    out.append((.68*sin(t), .1*w - .24 - .1*sin(t)**2,
                .27*sin(2*t) + .09*w + .03, SNOW))
    for side in (-1, 1):
        u = t / (2*pi)
        out.append((side*(.5*u + .1*sin(5*u)) + .08*w,
                    -.27 - .12*sin(4*u) + .03*w, -1.05*u, SNOW))
    t, w = np.mgrid[0:1:420j, 0:1:2j]         # fairy lights
    a, R = 5.2*pi*t, 1.18 + .42*sin(5*t + .4)
    out.append((R*cos(a), R*sin(a),
                -1.15 + 3.75*t + .004*w, GOLD))
    return out


# --- Browser renderer (groups points by color for faster loading) ---
from collections import defaultdict
import subprocess
import sys

try:
    import plotly.graph_objects as go
except ModuleNotFoundError:
    subprocess.check_call([sys.executable, '-m', 'pip', 'install', 'plotly'])
    import plotly.graph_objects as go

parts = shape(bloom=1)
groups = defaultdict(list)
for x, y, z, color in parts:
    groups[color].append((x.ravel(), y.ravel(), z.ravel()))

traces = []
for color, arrs in groups.items():
    xs = np.concatenate([a[0] for a in arrs])
    ys = np.concatenate([a[1] for a in arrs])
    zs = np.concatenate([a[2] for a in arrs])
    traces.append(
        go.Scatter3d(
            x=xs, y=ys, z=zs,
            mode='markers',
            marker=dict(size=1.4, color=color, opacity=0.7),
            hoverinfo='skip',
        )
    )

fig = go.Figure(data=traces)
fig.update_layout(
    showlegend=False,
    paper_bgcolor='#050209',
    margin=dict(l=0, r=0, t=0, b=0),
    scene=dict(
        bgcolor='#050209',
        xaxis=dict(visible=False),
        yaxis=dict(visible=False),
        zaxis=dict(visible=False),
        aspectmode='data',
    ),
)
fig.write_html("bouquet.html", auto_open=True)
